# CHAPTER 5: FACE DETECTION, EMOTION RECOGNITION AND ENGAGEMENT TRACKING — THEORY AND IMPLEMENTATION

---

## 5.1 Introduction to Face Detection Theory

### 5.1.1 The Computer Vision Problem Defined

Face detection is the computational problem of locating all human faces within a digital image or video frame and returning their pixel-space bounding coordinates. It is distinct from face recognition (determining *who* the face belongs to) and face analysis (determining properties of the face such as expression or age). In the context of this project, face detection serves as the fundamental sensing layer — if no face is detected, no downstream analysis can occur. If a face vanishes from frame (student steps away, covers camera, or turns fully sideways), the system must interpret this as a disengagement signal.

The problem is substantially more complex than it initially appears, due to:
- **Scale variation:** A face might occupy 5000 pixels (close camera) or 200 pixels (distant camera) in the same application
- **Pose variation:** Faces photographed at yaw angles up to ±90° (profile view) look dramatically different from frontal faces
- **Occlusion:** Glasses, hair, hands, and facial masks partially occlude the face, removing features the model relies on
- **Lighting variation:** Dramatic shadows, backlighting, and low-light conditions radically alter pixel-level appearance
- **Expression variation:** Open mouths, closed/open eyes, and extreme expressions deform facial geometry significantly

### 5.1.2 Traditional Approaches vs. Deep Learning

**Viola-Jones (Haar Cascade) Approach:**
The Viola-Jones algorithm represents 20+ years of the state-of-art in classical computer vision face detection. Its core components are:
- **Haar-like features:** Rectangular difference operators (e.g., sum of white rectangle pixels minus sum of black rectangle pixels) computed exhaustively at every position and scale. A 24×24 pixel detection window has 160,000+ possible Haar features.
- **Integral image:** A preprocessing step that allows any rectangular sum to be computed in exactly 4 array lookups regardless of rectangle size, making Haar feature computation O(1).
- **AdaBoost:** Selects a small subset (~200) of the most discriminative features from the 160,000+ candidates and combines them into a strong classifier.
- **Attentional cascade:** Chains 30-50 increasingly complex stages. Simple stages (few features) quickly reject obvious non-face regions. Only ~0.01% of sub-windows pass all stages, concentrating computation on genuine face candidates.

**Limitations that motivated deep learning alternatives:**
- Requires exhaustive image pyramid to handle scale variation (12+ scales evaluated per frame)
- Rotation-sensitive: separate classifiers trained for each orientation (frontal, 30°, 45°, 60°, 90°)
- Limited to rigid template matching; cannot generalize across extreme expression or occlusion variations
- False positive rate increases significantly in complex textured backgrounds

**CNN-Based Deep Learning Detection:**
Modern face detection using CNNs fundamentally changes the approach from handcrafted features to learned representations. Convolutional layers automatically discover the optimal feature hierarchy for the task:

Layer 1 (Edges): Detects oriented edges at every point in the image → `[[0.2, -0.8, 0.1], ...]`

Layer 2 (Textures): Combines edge detectors to recognize texture patterns (skin texture, hair texture) → `[[texture_activation_map]]`

Layer 3 (Parts): Combines textures to detect facial parts (eye-like regions, nose-like regions) → `[[part_activation_map]]`

Layer 4 (Face): Combines parts into whole-face activation → `[[face_confidence_score]]`

The SSD (Single Shot Multibox Detector) architecture used in TinyFaceDetector predicts face locations and confidence scores simultaneously across multiple anchor positions and scales in a single forward pass, achieving real-time performance without a separate region proposal stage.

---

## 5.2 Emotion Recognition: Principles and Mathematical Techniques

### 5.2.1 Facial Action Coding System (FACS)

The scientific foundation for computational emotion recognition is Paul Ekman's Facial Action Coding System (FACS), developed in the 1970s. FACS provides a standardized taxonomy of facial muscle movements called **Action Units (AUs)**. There are 44 anatomically defined AUs covering every visible facial movement:
- **AU1 (Inner Brow Raise):** Medial frontalis muscle contraction
- **AU4 (Brow Lowerer):** Corrugator supercilii and depressor supercilii contraction
- **AU6 (Cheek Raiser):** Orbicularis oculi, orbital portion contraction
- **AU12 (Lip Corner Puller):** Zygomaticus major contraction

Universal basic emotions are defined as specific combinations of AUs:
- **Happiness:** AU6 + AU12 (Duchenne smile: cheek raise + lip corner pull)
- **Surprise:** AU1 + AU2 + AU5B + AU26 (brows up + upper lid raise + jaw drop)
- **Anger:** AU4 + AU5 + AU7 + AU23 + AU24 (brow lower + lid tighten + lip press)
- **Sadness:** AU1 + AU4 + AU15 (inner brow raise + brow lower + lip corner depressor)
- **Fear:** AU1 + AU2 + AU4 + AU5 + AU7 + AU20 + AU26 (complex compound)

CNN-based FER models implicitly learn to detect these AU patterns without being explicitly programmed with FACS knowledge, discovering the correlations from data.

### 5.2.2 Convolutional Neural Networks (CNN) for FER

The emotion classification pipeline processes the detected, aligned face region through a CNN architecture. The core computational primitive of a CNN is the **convolutional layer**, which applies a learned filter kernel `W` of size `k×k×C_in` across the input feature map:

```
(W * X)[i,j,c] = Σₘ Σₙ Σₖ W[m,n,k,c] · X[i+m, j+n, k]
```

Where `i,j` are the output spatial indices, `c` is the output channel index, and `m,n,k` enumerate the kernel dimensions.

**Depthwise Separable Convolution (MobileNet):**
Standard convolutions applied to a `H×W×C_in` feature map with `C_out` filters of size `k×k` have computational cost: `H × W × k² × C_in × C_out`

MobileNet replaces this with depthwise separable convolution, factored into:
1. **Depthwise convolution:** Each input channel convolved independently with one filter → Cost: `H × W × k² × C_in`
2. **Pointwise convolution:** 1×1 convolutions mix channel information → Cost: `H × W × C_in × C_out`

Total cost: `H × W × C_in × (k² + C_out)`, which is `k²/(k² + C_out) ≈ 8-9×` cheaper than standard convolution for k=3, C_out=256.

This efficiency reduction is what makes MobileNet-based FER feasible in real-time browser execution.

### 5.2.3 Batch Normalization and Dropout

**Batch Normalization** normalizes activations within each training mini-batch:
```
BatchNorm(x) = γ · ((x - μ_batch) / √(σ²_batch + ε)) + β
```
Where `γ` and `β` are learned scale and shift parameters. This prevents internal covariate shift, enabling higher learning rates and more stable training, which is critical for deep FER networks.

**Dropout** randomly zeros `p%` of neurons during training, preventing co-adaptation and improving generalization to unseen faces and lighting conditions.

### 5.2.4 Activation Functions and Softmax Classification

Non-linear activation functions enable CNNs to model the complex, non-linear relationships between facial geometry and emotional category:

**ReLU (Rectified Linear Unit):**
```
f(x) = max(0, x)
```
ReLU is the standard choice for hidden layers due to:
- Computational simplicity (single comparison operation)
- No vanishing gradient for positive activations
- Sparse activation (negative values → 0) which helps with network regularization

**Softmax (Output Layer):**
The final dense layer produces `L` logit values `z₁, z₂, ..., z₇` (one per emotion class). Softmax converts these to a proper probability distribution:
```
P(class_i) = e^(z_i) / Σⱼ e^(z_j)     for j = 1 to 7
```

Properties:
- All outputs are positive (exponential function)
- All outputs sum to 1.0 (normalized probability distribution)
- Amplifies the largest logit while suppressing smaller ones (winner-takes-most behavior)

**Example output for confident "Happy" prediction:**
```
{
  z = [-1.2, 3.8, -0.5, -2.1, 0.3, -1.8, 0.4]  // Raw logits
  P = [0.04, 0.82, 0.08, 0.02, 0.19, 0.02, 0.20] // After softmax (normalized)
  // → Dominant: "Happy" (index 1) with 82% confidence
}
```

---

## 5.3 Attention and Engagement Tracking Formulations

### 5.3.1 Head Pose Estimation: Geometric Foundation

Head pose estimation determines the 3D rotation of the head relative to the camera coordinate frame. Given the 2D pixel coordinates of 68 facial landmarks from the face-api.js landmark detector, we can apply the **Perspective-n-Point (PnP)** algorithm to recover the 3D rotation and translation that explains the observed 2D projections.

The PnP problem solves for rotation matrix **R** and translation vector **t** such that:
```
s · [uᵢ, vᵢ, 1]ᵀ = K · [R | t] · [Xᵢ, Yᵢ, Zᵢ, 1]ᵀ
```

Where:
- `(uᵢ, vᵢ)` are the 2D pixel coordinates of landmark `i`
- `(Xᵢ, Yᵢ, Zᵢ)` are the known 3D model coordinates of the same landmark in a generic face model
- `K` is the camera intrinsic matrix (focal length, principal point)
- `s` is a scale factor
- `R` is a 3×3 rotation matrix encoding head orientation
- `t` is the 3D translation of the head in camera space

Once **R** is solved, it is decomposed into Euler angles:
- **Pitch (θₓ):** Rotation around the X-axis → Nodding up/down
- **Yaw (θᵧ):** Rotation around the Y-axis → Turning left/right
- **Roll (θᵤ):** Rotation around the Z-axis → Tilting sideways

**Angular thresholds for attention classification:**

| Rotation Type | Thresholds | Attention Status |
|--------------|-----------|-----------------|
| Yaw | \|θᵧ\| < 20° | Looking at screen (FULL) |
| Yaw | 20° ≤ \|θᵧ\| < 35° | Slight deviation (PARTIAL) |
| Yaw | \|θᵧ\| ≥ 35° | Looking away (NONE) |
| Pitch | θₓ > 25° (down) | Looking at phone/desk (NONE) |
| Pitch | θₓ < -20° (up) | Looking at ceiling (NONE) |
| Pitch | -20° ≤ θₓ ≤ 25° | Normal range (FULL) |
| Roll | \|θᵤ\| < 30° | Normal head tilt (FULL) |

### 5.3.2 Temporal Smoothing via Exponential Moving Average

Raw frame-by-frame engagement scores are inherently noisy due to normal human behaviors: sneezing, looking at keyboard, momentarily looking at another screen. Instantly reflecting these transient movements in the engagement score would produce meaningless volatile data.

**Exponential Moving Average (EMA):**
```
EMA_t = α · S_t + (1 - α) · EMA_{t-1}
```

Where:
- `S_t` is the raw engagement score at time `t`
- `EMA_t` is the smoothed score at time `t`
- `α` is the smoothing factor (0 < α < 1)

When `α = 0.3`:
- **High α (close to 1):** Responds quickly to sudden changes → more reactive, noisier
- **Low α (close to 0):** Very smooth, slow to respond → more stable, lags behind reality
- **α = 0.3** provides a balanced response: requires ~3-4 seconds of sustained inattention before the score significantly drops

**Python pseudocode for the EMA algorithm:**
```python
alpha = 0.3
ema_score = 50.0  # Initialize at neutral engagement

for each_frame in video_stream:
    raw_score = compute_raw_engagement(frame)
    ema_score = alpha * raw_score + (1 - alpha) * ema_score
    
    if current_time - last_log_time > 5000:  # Every 5 seconds
        post_to_database(ema_score)
        last_log_time = current_time
```

### 5.3.3 Mathematical Formulation of the Complete Engagement Score

The Engagement Score `E` is a composite metric computed in three stages:

**Stage 1: Attention Factor (A)**
```
A = {
    1.00  if |Yaw| < 20° AND |Pitch| < 20°     (Full attention)
    0.60  if 20° ≤ |Yaw| < 35° OR 20° ≤ |Pitch| < 30°  (Partial)
    0.10  if |Yaw| ≥ 35° OR Pitch > 25° OR Pitch < -20°  (Away)
    0.00  if no face detected                   (Absent)
}
```

**Stage 2: Emotion Modifier (M)**

**TABLE 5.1: Emotion Weights Applied to Engagement Calculation**

| Emotion | Weight (M) | Cognitive Rationale |
|---------|-----------|---------------------|
| Happy | +0.25 | Peak interest, comprehension confirmation, positive reinforcement |
| Neutral | +0.15 | Active baseline listening, calm processing |
| Surprise | +0.10 (brief) / -0.15 (sustained) | Momentary discovery vs. prolonged confusion |
| Fear | -0.10 | Anxiety impairs learning; negative academic affect |
| Sad | -0.20 | Boredom, disconnection, emotional withdrawal from material |
| Angry | -0.30 | Deep frustration with material difficulty, UI issues, or criticism |
| Disgust | -0.25 | Aversion to content; strong disengagement signal |

**Stage 3: Composite Score Calculation**
```
E_raw = (A × 70) + (M × 30)
E_raw = clamp(E_raw, 0, 100)
E_smooth = EMA(E_raw, α=0.3)
```

The split (70% attention, 30% emotion) reflects the relative predictive importance of head pose vs. emotional state for engagement, based on the literature (D'Mello et al., 2017 reports head pose as the strongest single predictor).

---

## 5.4 Detailed Code Explanation and Implementation Steps

### 5.4.1 Initialization and Asynchronous Model Loading

```typescript
// lib/face-detection.ts
import * as faceapi from 'face-api.js';

let modelsLoaded = false;

export async function loadModels(): Promise<void> {
    if (modelsLoaded) return;  // Idempotent — safe to call multiple times
    
    const MODEL_URL = '/models';
    
    // Parallel loading of all required model networks
    await Promise.all([
        faceapi.nets.tinyFaceDetector.loadFromUri(MODEL_URL),   // ~190KB
        faceapi.nets.faceLandmark68Net.loadFromUri(MODEL_URL),  // ~350KB
        faceapi.nets.faceExpressionNet.loadFromUri(MODEL_URL),  // ~310KB
        faceapi.nets.faceRecognitionNet.loadFromUri(MODEL_URL), // ~6.2MB
    ]);
    
    modelsLoaded = true;
    console.log('[face-detection] All models loaded successfully');
}
```

The `modelsLoaded` flag ensures models are loaded only once per browser session. Subsequent calls return immediately, making the function safe to call from multiple React components without performance penalty.

### 5.4.2 WebRTC Integration and Frame Acquisition

```typescript
// In FaceEnrollmentUpdater component
const videoRef = useRef<HTMLVideoElement>(null);
const canvasRef = useRef<HTMLCanvasElement>(null);
const streamRef = useRef<MediaStream | null>(null);

// Camera start with comprehensive error handling
const startCamera = useCallback(async () => {
    try {
        setStatus('starting');
        
        const stream = await navigator.mediaDevices.getUserMedia({
            video: { facingMode: 'user', width: { ideal: 640 }, height: { ideal: 480 } },
            audio: false,
        });
        
        streamRef.current = stream;
        const video = videoRef.current;
        
        if (video) {
            video.srcObject = stream;
            video.onloadedmetadata = async () => {
                await video.play();
            };
        }
        
        setCameraActive(true);
        setStatus('capturing');
        
        // Load AI models concurrently in background
        loadModels().catch(console.warn);
        
    } catch (err: any) {
        setStatus('error');
    }
}, []);

// Camera cleanup — CRITICAL to prevent camera light staying on after unmount
const stopCamera = useCallback(() => {
    streamRef.current?.getTracks().forEach(t => t.stop());
    streamRef.current = null;
    if (videoRef.current) videoRef.current.srcObject = null;
    setCameraActive(false);
}, []);

// Cleanup on component unmount
useEffect(() => () => stopCamera(), [stopCamera]);
```

### 5.4.3 Real-Time Detection Processing Loop

```typescript
// Conceptual implementation of the continuous detection loop
useEffect(() => {
    if (!cameraActive || !videoRef.current) return;
    
    let animationFrameId: number;
    let lastLogTime = Date.now();
    const EMA_ALPHA = 0.3;
    let emaScore = 50;
    
    const detect = async () => {
        const video = videoRef.current;
        if (!video || video.readyState < 2) {
            animationFrameId = requestAnimationFrame(detect);
            return;
        }
        
        // Run full detection pipeline
        const result = await faceapi
            .detectSingleFace(video, new faceapi.TinyFaceDetectorOptions({
                inputSize: 224,       // Smaller = faster but less accurate
                scoreThreshold: 0.5  // Only accept detections with 50%+ confidence
            }))
            .withFaceLandmarks()
            .withFaceExpressions();
        
        if (result) {
            // Extract emotion distribution
            const emotions = result.expressions;
            const dominantEmotion = Object.entries(emotions)
                .sort(([, a], [, b]) => b - a)[0][0];
            
            // Compute raw engagement score
            const attentionScore = computeAttentionFromLandmarks(result.landmarks);
            const emotionModifier = EMOTION_WEIGHTS[dominantEmotion] ?? 0;
            const rawScore = Math.min(100, Math.max(0,
                (attentionScore * 0.7) + (emotionModifier * 30)
            ));
            
            // Apply EMA smoothing
            emaScore = EMA_ALPHA * rawScore + (1 - EMA_ALPHA) * emaScore;
            
            // Log to database every 5 seconds
            const now = Date.now();
            if (now - lastLogTime >= 5000) {
                await logEngagementToFirestore({
                    emotion: dominantEmotion,
                    engagementScore: Math.round(emaScore),
                    timestamp: new Date().toISOString()
                });
                lastLogTime = now;
            }
        }
        
        // Schedule next frame
        animationFrameId = requestAnimationFrame(detect);
    };
    
    detect();
    
    return () => cancelAnimationFrame(animationFrameId);
}, [cameraActive]);
```

### 5.4.4 System Workflow and Continuous Processing Loop

The continuous processing architecture leverages `requestAnimationFrame`, a browser-native API that calls the provided callback at the display's refresh rate (typically 60Hz), synchronized with the display's vsync signal. This provides several advantages over `setInterval`:
- Pauses automatically when the browser tab is hidden (conserving CPU/GPU)
- Synchronized with display refresh for smooth canvas rendering
- Not affected by JavaScript event loop delays that affect `setInterval` timing precision

The engagement log API endpoint (`/api/engagement-log`) handles received data:
```typescript
// app/api/engagement-log/route.ts
export async function POST(request: Request) {
    const { studentId, sessionId, emotion, engagementScore } = await request.json();
    
    // Verify authentication
    const token = request.headers.get('Authorization')?.split('Bearer ')[1];
    const decodedToken = await adminAuth.verifyIdToken(token);
    
    // Write to Firestore
    const db = adminFirestore;
    await db
        .collection('sessions').doc(sessionId)
        .collection('engagementLogs')
        .add({
            studentId,
            emotion,
            engagementScore,
            timestamp: admin.firestore.FieldValue.serverTimestamp()
        });
    
    return Response.json({ success: true });
}
```

---

*End of Chapter 5*
