# CHAPTER 3: METHODOLOGY

---

## 3.1 Overview of Methodology

This project's methodology is centered on a **client-edge-first architecture** — a deliberate and principled design decision that fundamentally distinguishes this system from conventional server-side video analytics platforms. The core insight driving this methodology is that the most computationally sensitive parts of the pipeline (face detection, landmark extraction, emotion classification) can and should execute entirely on the student's local device, while the server's role is reduced to lightweight JSON telemetry aggregation and the dashboard's role is pure data visualization.

### 3.1.1 Architectural Philosophy: Why Edge-First?

Traditional approaches to classroom monitoring have proposed architectures where student video streams are sent to a central server, processed by GPU-accelerated deep learning pipelines, and results returned for display. While technically feasible, this approach suffers from five critical failure modes:

1. **Privacy violation:** Continuous video streams of students — particularly minors — sent to third-party servers create severe legal and ethical liability under GDPR, FERPA, and similar regulations.
2. **Bandwidth requirements:** A 640×480 H.264 video stream at 30 FPS requires approximately 500 Kbps per student. For a class of 60 students, this translates to 30 Mbps of sustained upstream bandwidth — completely impractical in most educational network environments.
3. **Server cost:** GPU inference at 30 FPS for 60 concurrent video streams requires significant cloud GPU infrastructure. At AWS pricing for G4 instances, this could cost $5-15 per classroom-hour — economically prohibitive for most institutions.
4. **Latency:** The round-trip of video upload → server inference → result download introduces 200-500ms latency, making real-time feedback impossible.
5. **Single point of failure:** Server downtime renders the system completely non-functional for all students simultaneously.

The edge-first approach eliminates all five failure modes:
- **Privacy:** Video never leaves the device
- **Bandwidth:** Only ~1KB of JSON telemetry per 5-second window per student
- **Cost:** Zero server-side inference cost
- **Latency:** 20-50ms local inference with immediate local feedback
- **Reliability:** Each student runs independently; server failure only affects dashboard display, not detection

### 3.1.2 Methodology Workflow

The end-to-end methodology follows this sequential flow:

```
[Student Opens Browser]
        ↓
[Authentication via Firebase Auth]
        ↓
[Face Enrollment (student-register-form.tsx / face-enrollment-updater.tsx)]
        ↓ 128-dim descriptor saved to Firestore
[Student Dashboard Loads (student-dashboard/page.tsx)]
        ↓
[Camera Permission Requested → WebRTC Stream Initialized]
        ↓
[AI Models Loaded into Browser Memory (TinyFaceDetector + Landmark68 + Expressions)]
        ↓
[requestAnimationFrame Loop: Detect → Landmark → Classify → EMA Smooth]
        ↓
[Every 5s: POST aggregated JSON to /api/engagement-log]
        ↓
[Firestore updates student session document]
        ↓
[Teacher Dashboard reads session documents → Recharts visualization]
```

---

## 3.2 Technology Stack Methodology

### 3.2.1 Next.js Framework (React Architecture)

Next.js serves as the full-stack meta-framework for the entire platform. The choice of Next.js over alternatives (plain Create React App, Vite, or Remix) was driven by four specific requirements:

**Server-Side Rendering (SSR) for Authentication Guards:** Next.js middleware can execute on the Edge Runtime before a page is served, checking authentication tokens and redirecting unauthenticated requests without client-side flicker. This is used in `middleware.ts` to protect dashboard routes.

**API Routes for Database Operations:** Next.js App Router API routes (`/api/...`) execute as Node.js serverless functions, providing secure, server-side access to Firebase Admin SDK for database writes. This prevents client-side code from having direct write access to sensitive database paths.

**TypeScript Integration:** The project uses TypeScript throughout (`.tsx` files), providing compile-time type safety for complex data structures like `DashboardMetrics`, `ReplayInsight`, and the Firebase document schemas.

**File-Based Routing:** The App Router's file-based routing system organizes the application into a clear hierarchy:
```
app/
├── student/
│   ├── login/page.tsx
│   └── register/page.tsx
├── student-dashboard/page.tsx
├── teacher-dashboard/page.tsx
└── api/
    ├── engagement-log/route.ts
    └── face-verify/route.ts
```

### 3.2.2 WebRTC Media Capture API

The `navigator.mediaDevices.getUserMedia()` API is the browser-native interface for accessing the device camera. In `student-register-form.tsx`, the camera initialization sequence is implemented as follows:

```typescript
const startCamera = useCallback(async () => {
    try {
        setFaceStatus('loading-models');
        
        // Request HD camera stream for better face detection accuracy
        const stream = await navigator.mediaDevices.getUserMedia({
            video: { 
                facingMode: 'user',      // Front-facing camera on mobile
                width: { ideal: 640 },   // Optimal width for face-api.js models
                height: { ideal: 480 }   // Optimal height for face-api.js models
            },
            audio: false,  // No audio required; eliminates microphone permission request
        });
        streamRef.current = stream;

        // Critical: VIDEO element must already be in DOM before assigning srcObject
        // This is achieved by keeping <video> always mounted with CSS display control
        const video = videoRef.current;
        if (video) {
            video.srcObject = stream;
            video.onloadedmetadata = async () => {
                try { await video.play(); } catch (e) { console.error('play error', e); }
            };
        }
        
        setCameraActive(true);
        setFaceStatus('capturing');
        
        // Load AI models concurrently while user positions face
        await loadModels();
        
    } catch (err: any) {
        // Comprehensive error handling for all failure modes
        if (err.name === 'NotAllowedError') {
            setError('Camera permission denied. Please allow camera access in browser settings.');
        } else if (err.name === 'NotFoundError') {
            setError('No camera found on this device.');
        } else {
            setError('Could not access camera: ' + err.message);
        }
        setFaceStatus('error');
    }
}, []);
```

**Key architectural decisions:**
- The `<video>` element is **always present in the DOM** and controlled via CSS `display` property rather than conditional rendering. This prevents the React reconciler from unmounting/remounting the element during state transitions, which would cause `videoRef.current` to be `null` at the moment `srcObject` is assigned.
- The `streamRef` stores the `MediaStream` object, allowing proper track cleanup via `getTracks().forEach(t => t.stop())` when the component unmounts. This prevents the camera LED from remaining on after the user navigates away.
- AI model loading runs concurrently with the camera stream initialization, allowing the user to see themselves in the camera preview while models download/load in the background.

### 3.2.3 Client-Side AI Processing Module (Face-API.js)

Face-api.js is an open-source JavaScript library built on TensorFlow.js that provides three pre-trained neural network pipelines critical to this project:

**TinyFaceDetector:** A lightweight SSD-based face detector that runs entirely in the browser using WebGL acceleration. It accepts the video element as input and returns an array of `FaceDetection` objects, each containing:
- A `BoundingBox` with `{x, y, width, height}` pixel coordinates
- A `score` (confidence 0-1) indicating detection certainty

**FaceLandmark68Net:** A 68-point facial landmark predictor that takes a detected face region and outputs the positions of 68 anatomically defined facial keypoints:
- Jaw outline (points 0-16)
- Right and left eyebrow (points 17-21, 22-26)
- Nose bridge and tip (points 27-35)
- Right and left eye (points 36-41, 42-47)
- Outer and inner lip (points 48-59, 60-67)

**FaceExpressionNet:** A 7-class expression classifier that takes a face region and outputs a probability distribution:
```typescript
{
  neutral: 0.82,
  happy: 0.12,
  sad: 0.02,
  angry: 0.01,
  fearful: 0.01,
  disgusted: 0.00,
  surprised: 0.02
}
```

The model loading sequence is implemented in `lib/face-detection.ts`:
```typescript
export async function loadModels() {
    const MODEL_URL = '/models';  // Models stored in /public/models/
    await Promise.all([
        faceapi.nets.tinyFaceDetector.loadFromUri(MODEL_URL),
        faceapi.nets.faceLandmark68Net.loadFromUri(MODEL_URL),
        faceapi.nets.faceExpressionNet.loadFromUri(MODEL_URL),
        faceapi.nets.faceRecognitionNet.loadFromUri(MODEL_URL),
    ]);
}
```

Using `Promise.all` ensures all models load in parallel, minimizing total load time. Once cached by the browser's service worker or HTTP cache, subsequent loads complete from memory in milliseconds.

### 3.2.4 Firebase (Firestore + Authentication) Architecture

The project uses Firebase as its Backend-as-a-Service (BaaS) platform, providing two core services:

**Firebase Authentication** manages user identity. The `createUserWithEmailAndPassword` function creates a new user in Firebase Auth's secure user store, returning a `UserCredential` containing the unique `uid` (User Identifier):

```typescript
const userCredential = await createUserWithEmailAndPassword(
    auth, 
    formData.email, 
    formData.password
);
const user = userCredential.user;
await sendEmailVerification(user);  // Require email verification before login
```

**Cloud Firestore** stores all structured application data in a document-collection hierarchy:

```
users/
  {userId}/
    role: "student"
    fullName: "Dhanu Pala"
    email: "dhanu@example.com"
    rollNumber: "20CS001"
    department: "CSE"
    year: "3"
    section: "A"
    faceDescriptor: [0.034, -0.145, 0.002, ...]  // 128-element array
    faceEnrolled: true
    createdAt: Timestamp

sessions/
  {sessionId}/
    teacherId: "teacher_uid"
    subject: "Data Structures"
    startTime: Timestamp
    endTime: Timestamp
    
    engagementLogs/
      {logId}/
        studentId: "student_uid"
        timestamp: Timestamp
        emotion: "neutral"
        engagementScore: 87
        attentionScore: 92
        headPose: { pitch: -5, yaw: 8, roll: 2 }
```

This schema design separates immutable user profile data (face descriptor, academic info) from time-series session data (engagement logs), enabling efficient querying for both the Teacher Dashboard (session-level aggregation) and Student Dashboard (individual history retrieval).

### 3.2.5 Authentication and Secure Role-Based Routing

The `useUser` hook (`firebase/auth/use-user.ts`) provides a reactive, subscription-based interface to the current authentication state across all components:

```typescript
// In student-dashboard/page.tsx
const { data: user, isLoading } = useUser();

// Auth Protection — redirect unauthenticated users
useEffect(() => {
    if (!isLoading && !user) {
        router.push('/student/login');
    }
}, [isLoading, user, router]);
```

This pattern ensures that:
1. While authentication state is loading (`isLoading: true`), a loading spinner is displayed
2. If auth resolves to null (not logged in), the user is immediately redirected to login
3. If auth resolves to a valid user, the dashboard renders with the user object populated

Role-based access control is enforced at the Firestore document level through Firebase Security Rules, ensuring that even if a student bypasses the frontend routing, they cannot read teacher-private data.

---

## 3.3 System Architecture and Data Flow

### 3.3.1 Complete Data Flow Diagram

```
┌─────────────────────────────────────────────────────────┐
│                   STUDENT DEVICE (Browser Edge)          │
│                                                          │
│  ┌────────────┐    ┌──────────────────────────────────┐ │
│  │  Webcam    │───▶│   WebRTC MediaStream (640×480)   │ │
│  │ Hardware   │    └──────────────┬───────────────────┘ │
│  └────────────┘                   │                      │
│                                   ▼                      │
│                    ┌──────────────────────────────────┐  │
│                    │  face-api.js (TensorFlow.js/WebGL)│  │
│                    │  • TinyFaceDetector               │  │
│                    │  • FaceLandmark68Net              │  │
│                    │  • FaceExpressionNet              │  │
│                    └──────────────┬───────────────────┘  │
│                                   │ {bbox, landmarks,    │
│                                   │  expressions}       │
│                                   ▼                      │
│                    ┌──────────────────────────────────┐  │
│                    │  Engagement Score Calculator      │  │
│                    │  E = f(headPose, emotions, EMA)   │  │
│                    └──────────────┬───────────────────┘  │
│                                   │ {emotion, score}     │
└───────────────────────────────────┼─────────────────────┘
                                    │ POST /api/engagement-log
                                    │ (≤1KB JSON every 5s)
                                    ▼
┌─────────────────────────────────────────────────────────┐
│               NEXT.JS API SERVER (Serverless)            │
│                                                          │
│  • Authenticates request via Firebase Admin SDK token    │
│  • Writes to Firestore: sessions/{id}/engagementLogs    │
└─────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────┐
│                  CLOUD FIRESTORE (NoSQL)                  │
│                                                          │
│  users/{uid}: { faceDescriptor, faceEnrolled, ... }     │
│  sessions/{id}/engagementLogs/{logId}: { score, ... }   │
└─────────────────────────────────────────────────────────┘
                                    │ Firestore realtime listener
                                    ▼
┌─────────────────────────────────────────────────────────┐
│              TEACHER DASHBOARD (Browser — React)         │
│                                                          │
│  • Recharts time-series engagement graph                 │
│  • Per-student emotion/status cards                      │
│  • Class-wide emotion distribution pie chart            │
│  • Alert highlighting for disengaged students            │
└─────────────────────────────────────────────────────────┘
```

---

## 3.4 Minimum Hardware and Software Specifications

### Table 3.1: Browser Compatibility and System Requirements

| Requirement Category | Minimum Specification | Recommended Specification |
|---------------------|----------------------|--------------------------|
| Browser | Chrome 80+, Firefox 75+, Edge 80+, Safari 15+ | Chrome 110+ (best WebGL support) |
| Camera | Any integrated 480p webcam | 720p webcam for better detection accuracy |
| RAM | 4GB system RAM | 8GB+ for smooth multitasking |
| CPU | Intel Core i3 8th gen / AMD Ryzen 3 3rd gen | Core i5 or better |
| GPU | Intel UHD 620 (WebGL 2.0 support required) | Any discrete GPU |
| Network (Student) | 1 Mbps upstream (JSON telemetry only) | 5 Mbps+ |
| Network (Teacher Dashboard) | 5 Mbps downstream | 20 Mbps+ |
| OS | Windows 10, macOS 10.15, ChromeOS, Ubuntu 18+ | Windows 11 / macOS 13 |

---

*End of Chapter 3*
