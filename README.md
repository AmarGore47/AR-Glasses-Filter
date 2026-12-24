# AR Glasses Studio Pro

A browser-based, zero-build Augmented Reality (AR) eyewear try-on and 3D Minions Party studio built with **Three.js**, **MediaPipe FaceMesh**, and **Tailwind CSS**.

**Live Demo:** https://ar-glasses-filter.vercel.app

## Features

- **Real-Time Multi-Face AR Tracking**: Tracks up to **5 simultaneous faces** via MediaPipe FaceMesh (`refineLandmarks: true`) with 3D nose-bridge anchoring, orthonormal head rotation, cheek-to-cheek adaptive scaling, and smooth lerp/slerp interpolation.
- **8 Procedural 3D Frame Shapes**:
  - Round, Wayfarer, Aviator, Cat-Eye, Oval, Slim Rect, Heart, and Hexagon.
  - Automatic flattering shape suggestion (`Round` vs `Wayfarer`) on initial face detection based on face height-to-width ratio.
- **Frame & Lens Customization**:
  - **8 Frame Colors**: Matte Black, Gold, Silver, Crimson, Cobalt, Emerald, Rose, and Violet.
  - **6 Lens Tints**: Sky Tint, Dark Shade, Amber, Sunset Pink, Emerald, and Clear Glass.
- **Cartoon Emoji Stickers**: Add 15 different emoji stickers to the frame tops and temples (or toggle off).
- **3D Minions Party Mode**:
  - Summons a procedural 3D Minion squad (**Kevin**, **Stuart**, and **Bob**) on top of each tracked head with denim overalls, Gru `'G'` pocket badges, blinking eyes, and Bob's banana prop.
  - Switch between hollow metallic **3D Minion Goggles** or regular custom glasses while in Party Mode.
  - **4 Choreographed Dance Animations**: Disco Groove, Crowd Wave, Banana Spin, and Rockstar.
- **Photo & Video Capture**:
  - **Photo Snapshot**: Captures a mirrored PNG image with a camera flash effect and triggers an automatic download.
  - **Video Recording**: Records the AR canvas (with microphone audio when permitted) to `.webm` (or `.mp4` where supported) with a live recording timer.
- **Unobstructed Viewport Controls**:
  - Toggle between **Fit** (natural uncropped aspect ratio) and **Fill** (full-screen cover) with synchronized 3D landmark projection.
  - Collapsible **Styles** drawer and **Hide UI / Show UI** clean preview mode.

## Tech Stack

- **3D Rendering**: [Three.js r128](https://threejs.org/) (`WebGLRenderer`, procedural `ExtrudeGeometry`, `MeshStandardMaterial`, `MeshPhysicalMaterial`, canvas textures)
- **Face Tracking**: [MediaPipe FaceMesh](https://google.github.io/mediapipe/solutions/face_mesh.html) (`@mediapipe/face_mesh@0.4.1633559619`)
- **Styling & UI**: [Tailwind CSS (CDN)](https://tailwindcss.com/) & [Inter](https://fonts.google.com/specimen/Inter)
- **Architecture**: Single-file static web app ([index.html](./index.html)) — no bundler or build step required.

## Getting Started

### 1. Clone the repository

```bash
gh repo clone AmarGore47/AR-Glasses-Filter
cd AR-Glasses-Filter
```

Or with Git:

```bash
git clone https://github.com/AmarGore47/AR-Glasses-Filter.git
cd AR-Glasses-Filter
```

### 2. Run locally

Because browsers require a secure context (`localhost` or `https://`) to grant camera and microphone permissions, serve the folder with any static HTTP server rather than opening `index.html` directly via `file://`:

```bash
# Using Node.js
npx serve .

# Or using Python
python -m http.server 8000
```

Then open the local URL (e.g., `http://localhost:8000`) in your browser and allow camera access.

## Deployment

This project is a static single-page application and deploys directly to **Vercel** without any build configuration:

```bash
npx vercel --prod
```

## Project Structure

```text
AR-Glasses-Filter/
├── index.html      # Complete AR Glasses Studio Pro application (UI, Three.js 3D builders, MediaPipe tracking)
├── README.md       # Project documentation
└── .gitignore      # Ignores .vercel, OS, and editor metadata
```
