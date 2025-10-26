# Nova Voice Assistant

## Overview
Nova is a voice-activated AI assistant web application with visual particle reactor interface. It provides conversational AI, music playback, alarm functionality, and camera-based vision analysis capabilities.

**Current Status**: Fully functional and deployed on Replit
**Last Updated**: October 26, 2025

## Project Architecture

### Technology Stack
- **Frontend**: Pure HTML, CSS, and JavaScript (single-page application)
- **AI Services**: 
  - OpenRouter API for text conversations (Meta LLaMA 3.1 8B Instruct)
  - OpenRouter TTS API for text-to-speech (OpenAI TTS-1 with Nova voice)
  - Vision analysis using LLaMA 3.2 11B Vision Instruct
- **Music**: YouTube IFrame API and YouTube Data API v3
- **Server**: Python 3.11 HTTP server with cache-control headers

### File Structure
```
.
├── index.html          # Main application (single-page app)
├── server.py           # Python HTTP server with no-cache headers
├── .gitignore          # Python gitignore patterns
└── replit.md           # Project documentation (this file)
```

## Features

1. **Voice Recognition**
   - Wake word activation: "Hey Nova", "OK Nova", or "Nova"
   - Continuous listening with browser Speech Recognition API
   - Natural language command processing

2. **AI Conversation**
   - Powered by Meta LLaMA 3.1 8B Instruct via OpenRouter
   - Context-aware responses with conversation history
   - AI-generated voice responses using OpenAI TTS-1

3. **Music Player**
   - YouTube integration for music search and playback
   - Voice commands: play, pause, resume, stop, loop, replay, skip
   - Fullscreen mode support
   - Text input for manual song search

4. **Alarm System**
   - Voice-activated alarm setting (e.g., "set alarm for 3:48 PM")
   - Multiple alarm support with visual list
   - Loud alarm sound with visual reactor indication
   - Manual alarm removal

5. **Camera Vision with Live Tracking**
   - Real-time camera access via browser MediaDevices API
   - AI-powered live image recognition using LLaMA 3.2 11B Vision
   - Continuous frame analysis (every 3 seconds)
   - Visual overlay with scan lines, corner brackets, and "LIVE" indicator
   - Detection information display showing identified objects, people, and features
   - Voice commands: "start camera", "stop camera", "start live tracking", "stop live tracking"
   - Context-aware responses when camera is active

6. **Visual Interface**
   - Particle reactor animation with 120+ particles
   - Color-coded states (pink: normal, red: alarm, cyan: thinking)
   - Responsive design for various screen sizes

## Setup Instructions

### API Keys Required
The application uses the following APIs (keys are embedded in index.html):
- **OpenRouter API**: For AI conversations and TTS
- **YouTube Data API v3**: For music search

**Security Note**: For production use, these keys should be moved to environment variables and handled server-side.

### Running Locally
1. Ensure Python 3.11 is installed
2. Run `python3 server.py`
3. Access the application at `http://localhost:5000`
4. Click the particle reactor to enable microphone access
5. Say "Hey Nova" to start interacting

### Replit Environment
- Server binds to `0.0.0.0:5000` for Replit proxy compatibility
- Cache-control headers prevent stale content in iframe preview
- Port reuse enabled for smooth workflow restarts

## Browser Compatibility

**Required Browser Features**:
- Web Speech API (SpeechRecognition)
- MediaDevices API (for camera)
- Canvas API
- Audio API
- ES6+ JavaScript support

**Best Supported**:
- Google Chrome
- Microsoft Edge
- Safari (with permissions)

## Recent Changes

### October 26, 2025 (Latest Session)
- **Implemented always-on speech recognition**:
  - Added auto-restart functionality for continuous wake word listening
  - No longer requires clicking the orb to resume after each interaction
  - Implemented robust manual stop control to prevent unwanted auto-restarts
  - Added intelligent timeout delays (100ms normal, 500ms error recovery)
  - Error handling with auto-recovery for common issues (no-speech, audio-capture)
  - Double-check mechanism in callbacks to respect user manual stop commands

- **Enhanced live tracking display**:
  - Added real-time timestamp updates on both overlay and detection panel
  - Implemented "ANALYZING..." status indicator during AI processing
  - Separated overlay rendering from detection updates for 60fps smooth animation
  - Pulsing "LIVE" indicator with continuous animation loop
  - Timestamps update every frame for truly live feel

### October 26, 2025 (Initial Setup)
- Imported from GitHub repository
- Fixed duplicate JavaScript code causing "Recognition already declared" error
- Created Python HTTP server with cache-control headers
- Configured Replit workflow for port 5000
- Added SO_REUSEADDR to prevent port conflicts on restart
- Created project documentation
- **Enhanced camera vision with live tracking feature**:
  - Added real-time object detection with continuous frame analysis
  - Implemented visual overlay canvas with sci-fi style HUD effects
  - Added detection info panel showing AI-identified objects in real-time
  - Created toggle controls for live tracking on/off
  - Added voice commands for live tracking control
  - Analysis runs every 3 seconds to balance performance and API usage

## User Preferences
- None specified yet

## Known Limitations
1. API keys are currently embedded in HTML (should be server-side for production)
2. YouTube API quota limits may apply
3. Camera features require HTTPS in production
4. Speech Recognition requires user interaction to start (browser security)
5. Browser compatibility limited to Speech API-supporting browsers

## Future Enhancements (Optional)
- Move API keys to server-side environment variables
- Add authentication/user accounts
- Implement server-side API proxying for security
- Add more music sources beyond YouTube
- Implement persistent alarm storage
- Add voice customization options
- Support multiple languages
