# System Design: NavDurga

## Architecture Overview
The system follows a hybrid **PWA (Progressive Web App)** architecture with an "Offline-First" approach.

### Components
1. **Frontend (Client):**
   - Technology: React.js + Service Workers.
   - Role: Handles UI, offline caching, and Bluetooth Low Energy (BLE) broadcasting.

2. **Backend (Server):**
   - Technology: Node.js / Express.
   - Role: API Gateway for trusted contacts and police integration.

3. **Intelligence Layer (AWS):**
   - **Amazon Bedrock (Titan Text G1):** Generates context-aware safety advice.
   - **Amazon Location Service:** Provides geofencing for "Red Zones".

## Data Flow
[User SOS] -> [Check Connectivity]
    |-- (If Online) --> [Firebase DB] --> [Alert Contacts]
    |-- (If Offline) --> [Bluetooth Mesh] --> [Nearby Device] --> [Cloud]

## Database Schema
- **Users:** `{ id, name, emergency_contacts, safe_pin }`
- **Incidents:** `{ id, location, timestamp, audio_snippet, ai_severity_score }`
-
