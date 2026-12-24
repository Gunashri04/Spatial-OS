# Spatial OS

### A Modular Spatial Computing and Extended Reality Platform

Spatial OS is an Android-based spatial computing platform designed to bring digital 3D experiences into the physical world. It combines augmented reality tracking, real-time 3D rendering, computer vision, gesture-based interaction, and spatial audio through a modular engine architecture.

The project aims to provide a foundation for immersive applications, interactive 3D environments, and real-world spatial experiences.

![Spatial OS Architecture](spatialos_architecture.png)

---

## Overview

Traditional mobile applications mainly operate through flat, two-dimensional interfaces. Spatial OS explores a different approach by combining the physical environment with interactive digital objects.

The platform is structured around an Android application and a reusable spatial engine. The engine separates tracking, sensing, rendering, vision, interaction, scene management, and audio into independent modules.

This modular design makes it easier to extend the platform, integrate new capabilities, and develop spatial applications.

## Key Features

### 1. Augmented Reality and Spatial Tracking
- ARCore-based environmental tracking.
- Plane detection and visualization.
- Spatial anchors and pose tracking.
- AR session and lifecycle management.
- Tracking state and device capability handling.

### 2. Real-Time 3D Rendering
- Filament-based rendering architecture.
- 3D model loading and asset management.
- GLB/GLTF model support.
- Lighting and shadow management.
- Material handling and object highlighting.
- Camera background rendering components.

### 3. Hand Tracking and Computer Vision
- MediaPipe-based hand landmark detection components.
- Hand landmark conversion and filtering.
- Asynchronous hand-tracking pipeline.
- Depth estimation components.
- Image segmentation components.

### 4. Gesture-Based Interaction
- Gesture detection and state management.
- Raycasting and object selection.
- Spatial manipulation components.
- Bounding-box and collision detection.
- Floating spatial menus and hand-pointer components.

### 5. Interactive 3D Scene Management
- Scene graph architecture.
- 3D model registration and management.
- Object visibility management.
- Animation state and curve components.
- Spatial annotations.
- Model sectioning and disassembly workflow components.

### 6. Spatial Audio
- Audio asset loading and playback components.
- Spatial audio engine architecture.
- Audio listener and spatial audio source management.

### 7. Modular Integration Architecture
- Independent engine modules.
- Defined module contracts and interfaces.
- Engine lifecycle and configuration management.
- Flutter platform integration bridge.
- OpenXR-related session and input integration components.

### 8. Diagnostics and Performance Monitoring
- Engine logging.
- Performance sampling.
- Metrics collection.
- Diagnostic overlay components.
- Engine state and error handling.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Kotlin |
| Platform | Android |
| Build System | Gradle |
| Build Configuration | Kotlin DSL |
| AR Framework | Google ARCore |
| 3D Rendering | Google Filament |
| Rendering Integration | SceneView |
| Computer Vision | Google MediaPipe |
| Asynchronous Processing | Kotlin Coroutines |
| UI Development | Android XML Layouts, AndroidX |
| 3D Asset Formats | GLB / GLTF |
| Integration Bridges | Flutter, OpenXR |

### Important Dependencies

- Android Gradle Plugin: 8.5.2
- Kotlin: 1.9.24
- ARCore: 1.44.0
- SceneView: 2.2.1
- MediaPipe Tasks Vision: 0.10.14
- Kotlin Coroutines Android: 1.7.3
- Java Compatibility: Java 17

---

## Project Architecture

Spatial OS follows a modular, layered architecture.

```text
Spatial OS
│
├── Android Application Layer
│   ├── Main Activity
│   ├── Application UI
│   ├── Help Guide
│   ├── Storage Picker
│   └── Spatial Annotation Overlay
│
└── Spatial Engine
    │
    ├── Core
    │   ├── Contracts
    │   ├── Errors
    │   ├── Mathematics
    │   └── Engine Types
    │
    ├── Platform
    │   ├── Permissions
    │   ├── Device Capabilities
    │   └── AR Sessions
    │
    ├── Sensing
    │   ├── Camera
    │   ├── Depth
    │   └── IMU
    │
    ├── Tracking
    │   ├── SLAM
    │   ├── Plane Detection
    │   ├── Anchors
    │   └── Relocalization
    │
    ├── Vision
    │   ├── Hand Tracking
    │   ├── Depth Estimation
    │   └── Segmentation
    │
    ├── Renderer
    │   ├── Filament
    │   ├── Camera Rendering
    │   ├── Lighting
    │   └── Materials
    │
    ├── Interaction
    │   ├── Gestures
    │   ├── Raycasting
    │   ├── Physics
    │   └── Spatial UI
    │
    ├── Scene Graph
    │   ├── Models
    │   ├── Animation
    │   ├── Visibility
    │   └── Annotations
    │
    ├── Audio
    ├── Network
    ├── Diagnostics
    └── Integration Bridges
        ├── Flutter
        └── OpenXR
```

## Repository Structure

```text
Spatial-OS/
│
├── app/
│   └── Android application module
│       ├── src/main/kotlin/
│       ├── src/main/res/
│       └── src/main/assets/
│
├── engine/
│   └── Modular spatial engine
│       ├── src/main/kotlin/
│       │   └── com/spatialos/engine/
│       │       ├── application/
│       │       ├── audio/
│       │       ├── bridge/
│       │       ├── core/
│       │       ├── diagnostics/
│       │       ├── interaction/
│       │       ├── network/
│       │       ├── platform/
│       │       ├── renderer/
│       │       ├── scenegraph/
│       │       ├── sensing/
│       │       ├── tracking/
│       │       └── vision/
│       │
│       ├── assets/
│       └── docs/
│
├── AR-ENGINE/
│   └── AR architecture documentation
│
├── docs/
│   └── Application plans and execution documents
│
├── paper/
│   ├── Architecture papers
│   ├── IEEE whitepaper
│   └── Architecture diagrams
│
├── gradle/
│   └── Gradle wrapper
│
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── spatialos_architecture.png
└── README.md
```

---

## Getting Started

### Prerequisites

Install the following tools before running the project:

- Android Studio
- Android SDK
- JDK 17
- Git
- An Android device or emulator for testing

**Recommended:** Use a physical Android device that supports Google ARCore for augmented reality testing. ARCore support depends on the device and its installed Google Play Services for AR.

### 1. Clone the Repository

```bash
git clone https://github.com/Gunashri04/Spatial-OS.git
```

### 2. Open the Project

1. Open Android Studio.
2. Select **Open**.
3. Choose the cloned `Spatial-OS` folder.
4. Allow Gradle to sync the project.
5. Install any missing Android SDK components if prompted.

### 3. Build the Application

On Windows, open the project terminal and run:

```bash
gradlew.bat assembleDebug
```

On macOS or Linux:

```bash
./gradlew assembleDebug
```

### 4. Run the Application

Connect an Android device with USB debugging enabled.

Then run:

```bash
gradlew.bat installDebug
```

Alternatively, use the **Run** button in Android Studio.

> Note: A successful build does not guarantee that every engine subsystem is fully operational. Some capabilities require compatible hardware, runtime permissions, device services, and further integration.

---

## 3D Assets

The project includes sample 3D models for spatial visualization and rendering experiments.

| Model | Format |
|---|---|
| Toyota 2JZ Engine | GLB |
| V8 Engine | GLB |
| Turbofan Engine | GLB |
| Engine Model | GLB |
| Helmet Model | GLB |

Additional rendering materials and the MediaPipe hand-landmarker model are included in the engine assets directory.

---

## Documentation

The repository includes technical documentation covering the architecture, modules, and development plans.

| Documentation | Location |
|---|---|
| AR Engine Architecture | `AR-ENGINE/` |
| Application Master Plan | `docs/` |
| UI/UX Design Specification | `docs/SPATIALOS_UI_UX_DESIGN_SPEC.md` |
| Engine Architecture | `engine/docs/` |
| Engine Technology Stack | `engine/docs/MASTER_TECHSTACK.md` |
| Architecture Papers | `paper/` |
| IEEE Whitepaper | `paper/SpatialOS_IEEE_Whitepaper.pdf` |

---

## Design Principles

Spatial OS is organized around the following engineering principles:

- **Modularity:** Separate engine responsibilities into independent components.
- **Extensibility:** Make it possible to add new spatial capabilities.
- **Separation of Concerns:** Keep platform, rendering, tracking, and interaction logic independent.
- **Reusability:** Design engine components for integration into different applications.
- **Performance Awareness:** Consider real-time rendering and asynchronous processing requirements.
- **Hardware Awareness:** Account for device capabilities, permissions, and runtime limitations.

---

## Project Status

Spatial OS is an actively developed spatial computing project.

The repository contains an Android application module, a modular Kotlin-based spatial engine, 3D assets, architecture documentation, and integration components.

Individual modules may be at different stages of implementation and integration. Refer to the source code and development documentation for the current implementation details.

---

## Future Development

Potential areas of continued development include:

- Improved spatial mapping and environmental understanding.
- More advanced hand and gesture interaction.
- Enhanced real-time rendering and occlusion.
- Persistent spatial anchors and relocalization.
- Expanded multi-device spatial synchronization.
- More complete Flutter and OpenXR integrations.
- Improved diagnostics and performance optimization.

---

## License

No open-source license has currently been specified. All rights are reserved by the repository owner unless a license is added.

---

## Author

**Spatial OS**  
An Android-based spatial computing and extended reality engineering project.

**GitHub Repository:**  
https://github.com/Gunashri04/Spatial-OS

---

*Building a foundation for interactive experiences beyond the screen.*