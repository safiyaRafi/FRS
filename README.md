# FRS Video Survey System

A specialized platform combining secure video surveying with real-time biometric verification. Built for high-integrity data collection environments like KYC or remote assessments.

## Core Features

- **Biometric Presence Verification**: Integrated `face-api.js` to ensure the respondent is present and alone during the session.
- **Transactional Submission Flow**: Multi-stage API (`/start` -> `/answers` -> `/media` -> `/complete`) ensures partial data capture even in case of network interruptions.
- **Automated Packaging**: Exports session data into a standardized ZIP archive containing metadata, high-quality video, and frame-specific snapshots.
- **Zero-Config Deployment**: Full Docker orchestration for both development and production environments.

## Technical Architecture

### Frontend (Next.js 15)
The frontend implements a robust state machine for the survey flow. It leverages the browser's `MediaRecorder` for full-length session auditing while simultaneously running a lightweight vision engine to provide instant user feedback.

### Backend (FastAPI + SQLAlchemy)
A high-performance asynchronous API layer. It manages media persistence, session integrity, and dynamic archive generation. The data layer is designed to be database-agnostic, supporting both SQLite for rapid prototyping and PostgreSQL for production.

## Key Design Decisions

### 1. Client-Side Inference
We process face detection on the client side to provide **zero-latency feedback**. This prevents users from completing a survey if their environment is unsuitable, saving bandwidth and server processing costs.

### 2. Session Integrity
By decoupling the recording from the answer submission, we ensure that if a user drops off, we still have their responses and can audit the session up to that point.

### 3. Native Metadata
The system automatically captures environment fingerprints (OS, Browser, Device) to provide context for biometric scores and assist in fraud detection.

## Setup & Execution

### Docker (Recommended)
```bash
docker-compose up --build
```

### Local Dev Script
```bash
./start_dev.sh
```
*Note: Ensure you have Node 20+ and Python 3.10+ installed if running outside Docker.*
