# Changelog

All notable changes to VeilChat will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

### Added
* **Veil Design System**: Added `VeilBrand`, `VeilTheme` tokens, and `test/components_test.dart` UI component test suite.
* **Backend Test Suite**: Added `server/test_backend.py` covering backend socket protocol and security checks.

### Changed
* **Security & Cryptography Hardening**: Hardened AES-256-GCM routines, randomized LSB steganography, TCP relay server (`server/server.py`), and media server (`server/media_server.py`) validation.
* **Database Consolidation**: Consolidated `DatabaseService` into `lib/services/database_service.dart` and removed the duplicate root service file.

### Fixed
* **Lifecycle & Memory**: Resolved voice-recording stream subscription leaks and modal overlay lifecycle issues in 1:1 and group chat screens.
* **Documentation**: Fixed backend unit test command path in `README.md` (`server/test_backend.py`).

---

## [1.0.0] - 2026-11-08

### Added
* **Authenticated Encryption**: Full AES-256-GCM message encryption paired with PBKDF2-HMAC-SHA256 (10,000 iterations) key derivation.
* **Randomized LSB Steganography**: Custom pixel-shuffling engine using SHA-256-seeded PRNG to hide encrypted payloads inside carrier PNG images.
* **Dual-Server Python Backend**:
  * Persistent TCP Socket Relay Server (Port 5000) with 20-byte fixed-header binary packet framing.
  * Flask HTTP Media Server (Port 5001) with streaming download, CORS, and 50MB file size limits.
* **WebRTC Voice & Video Calling**: Real-time peer-to-peer VoIP with Google STUN NAT discovery and TURN relay fallback.
* **Local Sovereign Storage**: SQLite database (`veilchat_v9.db`) with dynamic schema introspection and migration via `PRAGMA table_info`.
* **Glassmorphic UI**: Cyberpunk-inspired frosted glass aesthetic with fluid custom painters and unified haptic feedback.
* **Group Messaging**: Group chat room creation, invitation broadcasts, administrative roles (Kick/Promote/Demote), and member presence.
* **Offline Queuing**: Ephemeral message queue buffering on TCP relay with automatic delivery on recipient reconnection.
* **Release Tooling**: Automated unit tests for cryptography, steganography, and backend socket protocol; GitHub Actions CI workflow.
