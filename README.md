# 🚀 ClutchCache AI
### Never Miss Your Best Moment.

**An On-Device AI Live Highlight Capture & Reel Generation Engine**

ClutchCache AI is a privacy-first smartphone AI concept that automatically detects exciting moments during mobile gaming and recording sessions, saves important clips using a rolling video buffer, and helps users create shareable highlights without recording entire sessions.

Developed as a project proposal for the **iQOO Builder Cup – Open Innovation**.

---

## 💡 The Problem

Mobile gamers, cricket enthusiasts and content creators record hours of gameplay and events just to preserve a few memorable moments.

- Long recordings consume storage.
- Finding exciting moments manually takes time.
- Editing videos requires additional effort.
- Important moments can be missed while recording.

## ✨ Our Solution

ClutchCache AI transforms the smartphone into an intelligent moment-capturing companion.

It uses on-device AI to analyse permitted audio and visual signals, identify exciting events and automatically preserve relevant video segments.

## 🔥 Key Features

- **Smart Rolling Buffer:** Maintains a bounded window of recent video.
- **AI Moment Detection:** Identifies potential highlights using audio and visual signals.
- **Automatic Clip Saving:** Preserves video around detected events.
- **Smart Highlight Creation:** Helps prepare short, shareable clips.
- **Privacy First:** Core detection is designed to work locally without cloud uploads.
- **Storage Optimisation:** Avoids permanently saving entire sessions when only selected highlights are needed.

## ⚙️ How It Works

1. User starts a screen-recording session.
2. The smartphone captures permitted media input.
3. A rolling buffer temporarily maintains recent footage.
4. On-device AI analyses available signals.
5. The event detector identifies a potential highlight.
6. The relevant video segment is saved.
7. The user reviews and shares the highlight.

## 🧠 Proposed Technology Stack

| Technology | Purpose |
|---|---|
| Kotlin | Android development |
| Android Studio | Development environment |
| MediaProjection | User-authorised screen capture |
| CameraX / Camera2 | Camera input |
| MediaCodec | Video processing |
| TensorFlow Lite | On-device AI inference |
| Android APIs | Media and device integration |

Hardware acceleration, including NPU execution, will depend on supported device APIs and approved OEM integration.

## 🏗️ System Architecture

```text
Screen / Camera / Audio Input
             |
      Capture Controller
             |
       Rolling Buffer
             |
       Pre-processing
             |
   On-Device AI Detection
             |
      Event Detection
             |
      Clip Extraction
             |
   Local Highlight Library
             |
       Share / Export
```

See `assets/architecture.png` for the architecture diagram.

## 🎯 Target Users

- BGMI and mobile gamers
- Cricket enthusiasts
- Concert attendees
- Content creators
- Everyday smartphone users

## 📱 iQOO Integration

ClutchCache AI aims to demonstrate how smartphone hardware and AI can work together through:

- Efficient media processing
- On-device AI inference
- Memory management
- Hardware acceleration where supported
- Battery and thermal optimisation

## 🔐 Privacy & Security

- User-controlled recording sessions.
- Local-first AI processing.
- No cloud upload required for core functionality.
- User-controlled clip storage and deletion.
- Android permissions and capture restrictions respected.

## 🛠️ Development Roadmap

- [ ] Android capture interface
- [ ] User-authorised screen recording
- [ ] Rolling video buffer
- [ ] AI event detection
- [ ] Automatic clip extraction
- [ ] Highlight preview and export
- [ ] iQOO device optimisation
- [ ] Performance benchmarking

## 👥 Team

**Team Name:** TEAM GOGULA  
**Team Code:** WBPPH0

| Member | Role |
|---|---|
| Gogula Sankar | Team Lead |
| N Geeth Praneeth Sai | Team Member |
| Ramanathan Chidambaram | Team Member |

## 🏆 Competition

**iQOO Builder Cup – Open Innovation**

Project: ClutchCache AI

## 📌 Project Status

Currently at the concept and technical planning stage. The Android application, AI detection pipeline and device-specific hardware acceleration are planned development milestones, not yet completed features.

---

### Our Vision

**Capture less. Experience more. Never miss your clutch moment.**
