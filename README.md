# iTantra-Mesh

An offline, peer-to-peer emergency communication Android application built for disaster zones where cellular networks and internet infrastructure are unavailable.

iTantra-Mesh enables smartphones to form an ad-hoc mesh network over **Wi-Fi Direct** and **Bluetooth Low Energy (BLE)**, allowing trapped civilians and first responders to send voice or one-tap SOS alerts with automatic on-device translation across 10+ Indian languages.

---

## Key Features

- **100% Off-Grid Mesh Networking:** Uses Google Nearby Connections API (Wi-Fi Direct + BLE) to discover nearby devices and relay emergency payloads without cellular towers or Wi-Fi routers.
- **Multilingual Voice & Text Translation:** Performs offline Speech-to-Text (STT), Neural Machine Translation (NMT), and Text-to-Speech (TTS) across 10+ Indian regional languages (Hindi, Marathi, Gujarati, Tamil, Telugu, Kannada, Malayalam, Bengali, Odia, and English).
- **Embedded ICE Triage Profile:** Automatically bundles critical user details (name, age, blood group, medical conditions, and emergency contacts) into compact JSON SOS packets.
- **One-Tap Panic Presets:** Quick-trigger buttons for **Medical**, **Trapped**, **Water**, and **Food** emergencies alongside hands-free voice input.
- **Automated Delivery Confirmation (ACK):** Sends an automatic peer-to-peer acknowledgment with GPS coordinates back to the sender once an alert is received.
- **Background Foreground Guard:** Uses a persistent foreground service to prevent Android battery optimization (Doze mode) from terminating active BLE/Wi-Fi P2P scanning.

---

## Tech Stack

- **Language:** Kotlin, Java
- **UI Framework:** Jetpack Compose (Material 3)
- **P2P Networking:** Google Nearby Connections API (Wi-Fi Direct / BLE)
- **On-Device AI:** Google ML Kit (Offline Translation), TensorFlow Lite (Quantized STT/TTS)
- **Location Services:** Android Fused Location Provider API

---

## System Workflow

1. **Profile Setup:** User configures their local In-Case-of-Emergency (ICE) medical profile on first launch.
2. **SOS Trigger:** User records a voice message or taps a quick-action emergency preset.
3. **Packet Serialization:** The app attaches real-time offline GPS coordinates and ICE details into a lightweight JSON payload.
4. **Peer Discovery & Relay:** Nearby devices are discovered over BLE and connected via Wi-Fi Direct sockets to transmit the alert.
5. **Alert & Translation:** The receiver's device wakes up with a high-priority alert, translates the message locally, and reads it aloud via TTS.
6. **ACK Confirmation:** An automated confirmation packet is returned to update the sender's status to *SOS Delivered*.

---

## Getting Started

### Prerequisites
- Android Studio Ladybug or newer
- Android device running **Android 8.0 (API 26)** or higher (physical devices are required to test Wi-Fi Direct and BLE)

### Installation
1. Clone the repository:
   ```bash
   git clone [https://github.com/shreya95-web/iTantra-Mesh.git](https://github.com/shreya95-web/iTantra-Mesh.git)
