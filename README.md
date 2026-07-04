# PixelLite

**Lightweight Offline Image Processing Utility** — Compress • Convert • Resize

PixelLite is a cross-platform Flutter app that compresses, converts, and resizes images **entirely on-device** — no internet connection, no account, no images ever leaving your phone.

> Final Year Project — BS Computer Science, Government College University Faisalabad (2025–2026)

---

## ✨ Features

- **Compress** — Reduce image file size with adjustable JPEG quality, including an auto-target mode that hits a user-specified file size using a binary search algorithm (runs in O(log n) time, cut processing time from 8–12s down to under 2s).
- **Convert** — Switch between JPG, PNG, and WEBP with format-appropriate quality settings.
- **Resize** — Change image dimensions on-device.
- **100% Offline** — All processing happens locally via native platform codecs (libjpeg on Android, CoreImage on iOS). No network calls, ever.
- **History** — Local, persistent record of every processed image (stored with `shared_preferences`, no database needed).
- **Share Integration** — Appears as a share target in the OS share sheet, so images can be sent to PixelLite directly from any app.
- **No Sign-Up** — Install and use immediately, zero barriers to entry.
- **Dark Glassmorphism UI** — Modern frosted-glass interface using locally bundled Syne and DM Sans fonts (fully offline, no font downloads).

## 📱 Why PixelLite?

Most image tools force a tradeoff: web compressors (TinyPNG, Squoosh) need internet and raise privacy concerns, Adobe Lightroom needs a subscription, and most lightweight apps are either platform-locked or ad-heavy with limited format support. PixelLite fills that gap — offline-first, cross-platform, privacy-respecting image processing with a modern UI, at no cost.

## 🏗️ Architecture

PixelLite follows a **feature-first architecture** with clear separation of concerns across five layers:

```
lib/
├── features/
│   ├── compress/
│   ├── convert/
│   ├── resize/
│   ├── history/
│   └── settings/
├── providers/
│   └── image_processing_provider.dart   (State — ChangeNotifier)
├── services/
│   └── image_processing_service.dart    (Business logic)
├── platform/
│   ├── gallery_service.dart             (Platform-specific)
│   └── permission_service.dart
├── models/
│   └── processed_image.dart             (Data model)
└── core/
    ├── theme.dart
    └── constants.dart
```

- **Presentation** — Flutter widgets/screens per feature
- **State** — `Provider` + `ChangeNotifier` for reactive UI updates
- **Service** — Wraps native image-processing codecs
- **Platform** — Gallery access, permissions
- **Model** — Plain data classes (e.g. `ProcessedImage`)

## 🛠️ Tech Stack

| Category | Details |
|---|---|
| Framework | Flutter (Android & iOS) |
| Language | Dart ^3.11.5 |
| State Management | Provider (`^6.1.5`) with ChangeNotifier |
| Persistence | `shared_preferences` (no database required) |

### Key Packages

| Package | Purpose |
|---|---|
| `flutter_image_compress` | Core image compression/conversion (native codecs) |
| `image_picker` | Selecting images from device gallery |
| `path_provider` | Cross-platform file system paths |
| `shared_preferences` | Local history persistence |
| `share_plus` | Native OS share sheet integration |
| `receive_sharing_intent` | Lets PixelLite receive shared images from other apps |
| `gal` | Saving images to the device gallery (Android 13+ permission-safe) |
| `permission_handler` | Runtime permission management |
| `fluttertoast` | User feedback / validation toasts |

## 🚀 Getting Started

### Prerequisites
- Flutter SDK (Dart ^3.11.5)
- Android Studio / Xcode for platform builds

### Installation

```bash
git clone https://github.com/<your-username>/pixellite.git
cd pixellite
flutter pub get
flutter run
```

## 🗺️ Roadmap

| Priority | Feature | Target Version |
|---|---|---|
| High | Batch processing (multiple images at once) | v2.0 |
| High | Persist default format/quality settings | v1.1 |
| High | Unit tests for services & providers | v1.1 |
| Medium | Image cropping | v2.0 |
| Medium | Before/After comparison slider | v1.2 |
| Medium | HEIC input support (iOS) | v1.2 |
| Low | Onboarding flow | v1.1 |
| Low | Image rotation | v2.0 |
| Low | Localization (multi-language) | v3.0 |

### Known Limitations (v1.0)
- No batch processing yet — single image at a time
- Settings (default format/quality) aren't persisted across sessions
- No cropping or rotation tools
- WEBP is supported by the service layer but not yet exposed in all conversion UI dropdowns
- HEIC images aren't supported on Android (iOS-only native limitation)

## 👥 Authors

- **Muhammad Saif**
