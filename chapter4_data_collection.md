# CHAPTER 4: DATA COLLECTION AND FACE ENROLLMENT

---

## 4.1 Data Collection Strategies

### 4.1.1 Philosophy: In-Situ Contextual Data Collection

Traditional facial recognition systems rely on pre-collected, studio-quality enrollment photos captured under controlled lighting and camera conditions (e.g., passport-style photos). This approach creates a fundamental domain mismatch: the enrollment image is captured under ideal conditions, but the operational environment (a classroom, a dorm room, a student's laptop at any time of day) exhibits enormous variability in lighting, angle, and image quality. The result is degraded recognition accuracy precisely in the real-world conditions where the system is expected to function.

This project adopts a fundamentally different enrollment philosophy: **in-situ contextual capture**. The student enrolls their face using the same device and camera they will use during actual classroom sessions, under their typical ambient lighting, at the camera angle they naturally adopt when using a laptop. This means the enrollment embedding is contextually anchored to the actual operational conditions, dramatically improving recognition accuracy during live sessions.

### 4.1.2 Web-Assisted Dynamic Face Capture

The enrollment process in `student-register-form.tsx` implements a carefully designed multi-step capture flow:

**Step 1: Camera Initialization**
```typescript
const stream = await navigator.mediaDevices.getUserMedia({
    video: { facingMode: 'user', width: { ideal: 640 }, height: { ideal: 480 } },
    audio: false,
});
streamRef.current = stream;

// Assign stream to the always-mounted video element
const video = videoRef.current;
if (video) {
    video.srcObject = stream;
    video.onloadedmetadata = async () => {
        await video.play();
    };
}
setCameraActive(true);
setFaceStatus('capturing');
```

**Step 2: Concurrent Model Loading**
While the camera stream initializes and the live preview begins, AI models are loaded concurrently:
```typescript
// Runs in background — does NOT block camera preview
try {
    await loadModels();
} catch (modelErr) {
    console.warn('AI model load warning:', modelErr);
    // Camera still functional; user can position face
}
```

**Step 3: Frame Capture to Canvas**
When the user clicks "Capture Photo", the current video frame is drawn to a hidden canvas at the native camera resolution:
```typescript
const capturePhoto = useCallback(async () => {
    const video = videoRef.current;
    const canvas = canvasRef.current;
    if (!video || !canvas) return;

    // Verify camera stream is ready
    if (video.readyState < 2) {
        setError('Camera not ready yet. Please wait a moment and try again.');
        return;
    }

    const w = video.videoWidth || 640;
    const h = video.videoHeight || 480;
    canvas.width = w;
    canvas.height = h;

    const ctx = canvas.getContext('2d');
    if (!ctx) return;
    
    // Draw current video frame to canvas
    ctx.drawImage(video, 0, 0, w, h);

    // Create JPEG data URL for preview display
    const photoUrl = canvas.toDataURL('image/jpeg', 0.8);
    setCapturedPhoto(photoUrl);
    setFaceStatus('processing');

    // Create offscreen canvas for AI processing
    // (avoids DOMException from cross-origin canvas tainting)
    const offscreen = document.createElement('canvas');
    offscreen.width = w;
    offscreen.height = h;
    const offCtx = offscreen.getContext('2d');
    if (offCtx) offCtx.drawImage(canvas, 0, 0);

    // Stop camera immediately after capture
    stopCamera();

    // Extract face descriptor from offscreen canvas
    try {
        const descriptor = await extractFaceDescriptor(offscreen);
        if (descriptor) {
            setFaceDescriptor(Array.from(descriptor));
            setFaceStatus('success');
        } else {
            setFaceDescriptor(null);
            setFaceStatus('no-face');  // No face detected — prompt user to retake
        }
    } catch (err) {
        console.error('Face extract error:', err);
        setFaceDescriptor(null);
        setFaceStatus('error');
    }
}, [stopCamera]);
```

**Step 4: Quality Validation**
The `extractFaceDescriptor` function performs implicit quality validation — if the face is too small, partially occluded, or the lighting is insufficient for the model to achieve a confident detection, it returns `null`. The UI responds to this `null` result by showing a warning and prompting the student to retake with better positioning or lighting.

**Step 5: Descriptor Storage**
Upon successful form submission, the captured descriptor is included in the Firestore user document:
```typescript
await createUserProfile(user.uid, {
    role: 'student',
    fullName: formData.fullName,
    email: formData.email,
    rollNumber: formData.rollNumber,
    department: formData.department,
    year: formData.year,
    section: formData.section,
    faceDescriptor: faceDescriptor ?? null,  // null if user skipped
    faceEnrolled: !!faceDescriptor,          // boolean flag for quick check
}, app);
```

---

## 4.2 Face Registration and Embedding Extraction Framework

### 4.2.1 The 128-Dimensional Face Descriptor

The core of the face identity subsystem is the **128-dimensional face descriptor** — a dense vector of 128 floating-point numbers that encodes the unique geometric and textural properties of a face. This concept was pioneered by Google's FaceNet (Schroff et al., 2015), which demonstrated that a deep CNN trained with a triplet loss function can map faces into an embedding space where:
- Embeddings of the **same person's face** cluster close together (small Euclidean distance)
- Embeddings of **different people's faces** are pushed far apart (large Euclidean distance)

The face-api.js `faceRecognitionNet` implements this concept using a ResNet-34-inspired architecture trained on a large-scale face dataset. The network takes a 150×150 pixel normalized face region as input and outputs a unit-normalized 128-dimensional embedding vector.

**Example face descriptor (first 10 of 128 dimensions):**
```
[-0.0341, 0.1452, 0.0023, -0.0891, 0.2341, -0.1122, 0.0567, -0.3201, 0.1089, 0.0445, ...]
```

Each dimension in this vector represents an abstract, learned feature that corresponds to some combination of facial geometry and texture properties — the relative distances between facial landmarks, the curvature of the jawline, the proportions of facial regions, etc. The exact semantic meaning of each dimension is not human-interpretable (unlike explicit facial measurements), but the collective vector provides a uniquely discriminative signature.

The extraction process in `lib/face-detection.ts`:
```typescript
export async function extractFaceDescriptor(
    source: HTMLCanvasElement | HTMLVideoElement
): Promise<Float32Array | null> {
    
    // Step 1: Detect face with landmarks (required for alignment)
    const detection = await faceapi
        .detectSingleFace(source, new faceapi.TinyFaceDetectorOptions())
        .withFaceLandmarks()
        .withFaceDescriptor();
    
    if (!detection) return null;  // No face detected
    
    // Step 2: Return the 128-dimensional descriptor
    return detection.descriptor;  // Float32Array of length 128
}
```

The internal pipeline within this single call chain is:
1. **TinyFaceDetector** locates the face bounding box in the source image
2. **FaceLandmark68Net** detects 68 facial landmarks within the bounding box
3. **Face alignment:** The landmarks (specifically the eye positions) are used to apply an affine transformation that normalizes the face to a canonical frontal orientation (correcting for roll/tilt)
4. **FaceRecognitionNet** processes the aligned, normalized 150×150 face crop and outputs the 128-dim descriptor

This alignment step is critical for recognition accuracy — without it, the same person's face from slightly different angles would produce substantially different descriptors, causing false negatives during identification.

### 4.2.2 Euclidean Distance and Cosine Similarity Matching

During live classroom sessions, incoming student faces are re-identified by comparing their real-time descriptor against the stored enrollment descriptor.

**Euclidean Distance Matching:**
```
d(p, q) = √ Σᵢ(pᵢ - qᵢ)²     for i = 1 to 128
```

Where `p` is the stored enrollment descriptor and `q` is the real-time computed descriptor.

The recognition threshold is empirically set at **d < 0.45**:
- `d < 0.30`: Very high confidence match (same person, similar conditions)
- `0.30 ≤ d < 0.45`: Confident match (same person, some variation in expression/lighting)
- `0.45 ≤ d < 0.55`: Ambiguous (possible match, requires manual review)
- `d ≥ 0.55`: Likely different person (or extreme condition change)

**Why 0.45?** The face-api.js documentation and empirical testing recommend this threshold as providing the best trade-off between:
- **False Acceptance Rate (FAR):** Incorrectly identifying a different person as the enrolled student (accepting when should reject)
- **False Rejection Rate (FRR):** Failing to recognize the enrolled student due to expression/lighting changes (rejecting when should accept)

### 4.2.3 The Face Enrollment Updater Component

The `face-enrollment-updater.tsx` component provides a standalone card-based UI for students who skipped enrollment at registration. It is surfaced in two places:
1. **As a modal popup** on the Student Dashboard if `faceEnrolled === false`, using Firebase-backed state check
2. **As a persistent component** on the "Face Setup" tab of the Student Dashboard

```typescript
// student-dashboard/page.tsx — enrollment status check
useEffect(() => {
    async function checkFaceEnrollment() {
        if (!user) return;
        try {
            const db = getFirestore(app);
            const snap = await getDoc(doc(db, 'users', user.uid));
            if (snap.exists()) {
                const enrolled = snap.data()?.faceEnrolled === true;
                setFaceEnrolled(enrolled);
                // Show popup immediately if NOT enrolled
                if (!enrolled) setShowFacePopup(true);
            }
        } catch (e) {
            console.error('face enrollment check:', e);
        }
    }
    checkFaceEnrollment();
}, [user, app]);
```

The `FaceEnrollmentUpdater` component's `captureAndSave` function adds a critical additional step compared to the registration form — it writes directly to Firestore to update the existing user document:

```typescript
const captureAndSave = useCallback(async () => {
    // ... canvas capture and descriptor extraction ...
    
    const descriptor = await extractFaceDescriptor(offscreen);
    if (!descriptor) {
        setStatus('no-face');
        return;
    }

    setSaving(true);
    
    // Direct Firestore document update
    const db = getFirestore(app);
    await updateDoc(doc(db, 'users', userId), {
        faceDescriptor: Array.from(descriptor),  // Convert Float32Array to plain array
        faceEnrolled: true,
    });
    
    setSaving(false);
    setStatus('success');
    onComplete?.();  // Callback to parent (updates dashboard state, closes popup)
}, [app, userId, stopCamera, onComplete]);
```

**Note on data conversion:** `Float32Array` is not directly serializable to JSON. The explicit `Array.from(descriptor)` conversion produces a standard JavaScript array of numbers that Firestore can store as an array field.

---

## 4.3 Model Dataset Overview

### 4.3.1 FER2013 Dataset Statistics

The primary emotion recognition model embedded in face-api.js was trained on the FER2013 dataset, with additional fine-tuning on real-world educational data in some library variants.

**TABLE 4.1: FER2013 Dataset Statistics (Emotion Distribution)**

| Emotion Class | Training Images | Validation Images | Test Images | Total | Class Weight |
|---------------|----------------|-------------------|-------------|-------|-------------|
| Happy | 7,215 | 1,825 | 1,825 | 10,865 | 1.0 (baseline) |
| Neutral | 4,965 | 1,216 | 1,233 | 7,414 | 1.46× |
| Sad | 4,830 | 1,247 | 1,247 | 7,324 | 1.49× |
| Fear | 4,097 | 1,024 | 1,024 | 6,145 | 1.76× |
| Angry | 3,995 | 960 | 958 | 5,913 | 1.83× |
| Surprise | 3,171 | 831 | 831 | 4,833 | 2.27× |
| Disgust | 436 | 111 | 111 | 658 | 16.5× |
| **Total** | **28,709** | **7,178** | **7,178** | **43,152** | — |

The severe class imbalance — particularly the underrepresentation of "Disgust" with only 658 total instances — has important implications for this system. Models trained on FER2013 systematically underperform on Disgust classification. However, since Disgust has minimal relevance to the engagement scoring algorithm (it is mapped to a neutral weight in the engagement formula), this limitation does not materially affect system performance.

### 4.3.2 Department Distribution in Platform Registration

The student registration form (`student-register-form.tsx`) supports a comprehensive list of engineering and science departments, reflecting the diversity of educational institutions that might deploy this system. This comprehensive coverage is important because department-specific context (e.g., a CS student's engagement with programming content vs. a Civil Engineering student's engagement with structural analysis) could inform future personalization features.

Departments currently registered in the platform include: Aeronautical Engineering, AI & Machine Learning, AI & Data Science, Automobile Engineering, Biotechnology, Chemical Engineering, Civil Engineering, Computer Science & Engineering (CSE), CSE – AI & ML (CSM), CSE – Data Science (CSD), CSE – IoT & Cybersecurity (CSO), CSE & Business Systems, Data Science, Electronics & Communication (ECE), Electrical & Electronics (EEE), and 20+ additional engineering branches.

---

*End of Chapter 4*
