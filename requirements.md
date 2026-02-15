# Requirements: NavDurga

## User Stories
1. **WHEN** the user presses the SOS button **THE SYSTEM SHALL** broadcast a distress signal via Bluetooth Mesh if the internet is unavailable.
2. **WHEN** the user enters a new location **THE SYSTEM SHALL** use AWS Bedrock to analyze crowd sentiment and provide a safety score.
3. **WHEN** the user says "Help me NavDurga" **THE SYSTEM SHALL** trigger an emergency alert without touch input.
4. **WHEN** the user requests a route **THE SYSTEM SHALL** prioritize well-lit, government-verified paths over shorter but unsafe routes.

## Acceptance Criteria
- **Offline Capability:** The system must successfully relay a 1KB payload between devices without internet.
- **AI Latency:** Safety advice from AWS Bedrock must load within 2 seconds.
- **Privacy:** User location must only be shared during active SOS mode.
-
