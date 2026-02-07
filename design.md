# Design: Swasthya Sahayak (Smart Healthcare)

## 1. System Architecture

The system follows a **Hybrid Cloud-Edge Architecture** to support both powerful AI processing and offline capabilities for rural usage.

```mermaid
graph TD
    User["Rural User"] -->|"Voice/Text"| App["Mobile App (React Native)"]
    App -->|"Offline Mode"| LocalDB["LocalDB (SQLite/Realm)"]
    App -->|"Online Mode"| Gateway["API Gateway"]
    
    subgraph Cloud["Cloud Infrastructure"]
        Gateway --> Auth["Auth Service"]
        Gateway --> Backend["Backend API (FastAPI)"]
        
        Backend --> DB[("PostgreSQL")]
        Backend --> Cache[("Redis")]
        
        Backend --> AI_Orchestrator["AI Orchestrator"]
        AI_Orchestrator --> STT["Speech-to-Text (Whisper)"]
        AI_Orchestrator --> LLM["LLM (Gemini/GPT-4)"]
        AI_Orchestrator --> TTS["Text-to-Speech (Google/Azure)"]
        
        Backend --> Geo["Geo-Service (Google Maps API)"]
    end
```

## 2. Data Flow: Symptom Checking

1.  **Input:** User speaks symptoms in their local language.
2.  **Capture:** App records audio and checks connectivity.
    *   *If Offline:* App matches keywords against a local lightweight model/rule-engine (limited accuracy).
    *   *If Online:* App sends audio blob to API Server.
3.  **Processing (Cloud):**
    *   **STT:** Audio converted to text (e.g., Hindi "Mujhe bukhar hai" -> Text).
    *   **Translation:** Text translated to English for standardized processing.
    *   **Reasoning:** LLM analyzes symptoms against medical knowledge base prompt.
    *   **Response Generation:** LLM generates advice (safe, non-prescriptive guidance).
    *   **TTS:** Advice converted back to local language audio.
4.  **Output:** App plays audio and displays simple visual cards (Red/Yellow/Green indicators).

## 3. Component Design

### 3.1. Mobile Application (Frontend)
*   **Framework:** React Native (Expo).
*   **Key Modules:**
    *   `VoiceRecorder`: Handles audio capture and compression.
    *   `OfflineManager`: Syncs local data with cloud when connection is restored.
    *   `UI/UX`: High-contrast, icon-heavy interface for low literacy.

### 3.2. Backend Services
*   **API Framework:** FastAPI (Python) for high performance and async support.
*   **Database Schema (PostgreSQL):**
    *   `Users`: id, phone_hash, language_pref, age_group.
    *   `Consultations`: id, user_id, timestamp, symptoms_text, ai_response, rating.
    *   `Facilities`: id, name, type (PHC/Private), lat, long, specialty.

### 3.3. AI Safety Layer
*   **Input Guardrails:** Detects emergency keywords (e.g., "chest pain", "bleeding") and bypasses LLM to trigger immediate "Go to Hospital" SOS UI.
*   **Output Guardrails:** Ensuring advice is *informational* and not *prescriptive* (Disclaimer injection).

## 4. API Endpoints (Draft)

*   `POST /api/v1/auth/login` (OTP based)
*   `POST /api/v1/symptom/check` (Multipart audio/text)
*   `GET /api/v1/facilities/nearby?lat=...&long=...`
*   `POST /api/v1/user/sync` (Offline data sync)
