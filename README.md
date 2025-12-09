# 🦷 E-Dentist Realtime — Voice AI Agent for Jordanian Dental Clinics

**E-Dentist Realtime** is a next-generation, production-grade **voice AI agent** built for dental clinics in Jordan.
Powered by **Gemini Live**, **Model Context Protocol (MCP)**, and a fully modular **API-integrated backend**, it enables natural, low-latency, Arabic/English conversations for booking appointments, verifying patient identity, managing clinic data, and conducting automated front-desk operations.

This system implements:

* Real-time streaming voice assistant
* OTP verification flow
* Secure tool-calling pipeline
* Identity validation
* Recording engine (user + agent audio)
* API-backed MCP Tools
* Developer console + analytics hooks

Designed for real clinics, real patients, and real-world reliability.

---

## 🏗 Architecture

A fully updated, API-centric architecture:

```
Frontend (React + TypeScript)
    ↓
Gemini Live Client (LLM Streaming)
    ↓
VoiceAgentBootstrap (Tool Routing + OTP State Machine)
    ↓
Backend Proxy (/api/mcp/tools/*)
    ↓
MCP Server (API Adapter Layer)
    ↓
E-Dentist Backend API (Stage/Production)
    ↓
Database (MySQL, managed by E-Dentist BE)
```

### 🔑 Core Components

* **Frontend**
  React interface with real-time audio streaming, console controls, and event tracing.

* **Voice Engine**
  Live PCM capture, Gemini streaming, bidirectional audio transport, volume metering, and agent audio listeners.

* **MCP Client Bridge**
  A dedicated proxy layer that safely forwards all LLM tool calls to the backend.

* **MCP Server (API Adapter)**
  Converts MCP tools → E-Dentist API calls (Appointments, OTP, Doctors, Clinics, Vouchers).

* **Recording Subsystem**
  Captures user PCM, agent PCM, and generates both **separate WAV tracks** and a **merged conversation file**.

* **Security & Identity Layer**
  OTP verification, phonetic number parsing, identity steps, restricted tool access until verification completes.

---

## ✨ Features

### 🎤 Real-Time Voice Assistant

* Gemini Live streaming (LLM-in-the-loop)
* Low-latency agent responses
* Arabic/English bilingual mode with auto-detection
* Robust audio meters and session management

### 🔐 OTP Verification Flow

A full authentication pipeline:

1. User provides phone
2. System calls `send_otp` API
3. Backend stores `userId`
4. Agent blocks all tools except OTP-related ones
5. User provides code
6. System calls `verify_otp` API
7. User becomes verified → all tools unlocked

### 📞 Identity Flow

The agent collects identity in three steps:

1. **User name**
2. **Desired doctor / service / clinic**
3. **Phone number (normalized + validated)**

Integrated with OTP for fraud prevention.

### 🧠 API-Backed MCP Tools

All tools now use **remote API** instead of local DB:

* Appointment creation / update / cancellation
* Doctor & clinic lookup
* Voucher validation
* User search
* Logging & analytics

### 🎧 Full Call Recording Engine

The system stores **every voice session** as:

* `user_audio.wav`
* `agent_audio.wav`
* `conversation_merged.wav`

Perfect for:

* QA
* Audits
* Model fine-tuning
* Agent evaluation

### 🖥 Simple Voice Console

* Start/stop session
* Mute
* Reconnect
* PCM indicators
* Debug logs

---
## 🚀 Getting Started

### Prerequisites

* Node.js 18+
* MySQL (handled by E-Dentist API)
* Gemini API Key
* E-Dentist Stage/Prod API (endpoints)

---

## 📥 Installation & Setup (Updated)

### 1️⃣ Clone the repository

```bash
git clone https://github.com/arabaya3/E-Dentist.git
cd E-din-main
npm install
```

---

## 2️⃣Generate Prisma Client
⚠️ **Important:**
The  Prisma  inside `server/`
```bash
npx prisma generate
```

---

## 3️⃣Build the Backend and run

⚠️ **Important:**
The backend & Prisma client live inside `mcp-server/`,
so installation must happen **inside this folder**, not the root.

```bash
cd mcp-server
npm run build:mcp
node dist/index.js
```

---

## 4️⃣ Build the Frontend

```bash
cd ../     # go back to project root
npm run build
npm start
```

---

### Environment Variables

```ini
GEMINI_API_KEY=your_key
REACT_APP_GEMINI_API_KEY=your_key

# E-Dentist BE URLs
ED_API_BASE_URL=https://edentist-be-stage.../api/v1

# Security
ED_JWT_SECRET=...
PORT=5000
```

### Start Development Servers

```bash
# Backend Proxy Server
npm run start:backend

# MCP Server
npm run build:mcp
npm run start:mcp

# React Frontend
npm start
```

---

## 📋 MCP Tools Reference (Updated for API Integration)

### 🔐 OTP Tools

#### `send_otp`

Sends WhatsApp verification code.

```json
{
  "phoneNumber": "+9627XXXXXXXX"
}
```

#### `verify_otp`

Verifies the code + logs the user into the system.

```json
{
  "userId": 1234,
  "code": "55221"
}
```

---

### 📅 Appointment Tools

#### `create_appointment`

```json
{
  "doctorId": 2,
  "clinicId": 1,
  "serviceType": "Cleaning",
  "appointmentDate": "2024-12-15",
  "appointmentTime": "10:00",
  "patientName": "محمد",
  "patientPhone": "0791234567"
}
```

#### `update_appointment`

#### `cancel_appointment`

#### `search_appointments`

All forward to corresponding E-Dentist API endpoints.

---

### 🧭 Lookup Tools

#### `list_doctors`

Fetches doctors from API.

```json
GET /doctors?clinicId=1
```

#### `list_clinics`

#### `find_user_by_phone`

#### `find_user_by_name`

---

### 🎟 Voucher Tool

#### `validate_voucher`

```json
{
  "code": "WELCOME10"
}
```

---

### 📞 Logging Tool

#### `log_voice_call`

Used for analytics and conversation-level metadata.

---

## 🔧 Development

### Available Scripts

```bash
npm start                 # React
npm run start:backend     # Backend proxy
npm run build:mcp         # Compile MCP server
npm run start:mcp         # Run MCP server
npm run build             # Production build
npm test                  # Run tests
```

---

## 🎧 Recording Architecture

```
Audio Stream (User Mic) → user.pcm → user_audio.wav
Audio Stream (Agent PCM) → agent.pcm → agent_audio.wav
Merge Engine → conversation_merged.wav
```

Implemented in backend via:

```js
fs.createWriteStream("./recordings/user_audio.wav");
fs.createWriteStream("./recordings/agent_audio.wav");
fs.createWriteStream("./recordings/conversation_merged.wav");
```

---

## ✨ VoiceAgentBootstrap Highlights

### OTP State Machine

Before verification:

| Allowed Tools | Blocked Tools           |
| ------------- | ----------------------- |
| send_otp      | All appointment tools   |
| verify_otp    | All lookup tools        |
|               | All update/create tools |

### Tool Routing

```ts
async function callBackendTool(name, args) {
  return await fetch(`/api/mcp/tools/${name}`, { ... });
}
```

### Audio Handlers

* Push user PCM to backend
* Listen to `raw-agent-audio` event

---

## 🛡 Security Rules

### Before OTP verification:

* No tool allowed except OTP tools
* Phone number normalization & sanitization
* Deny digits unless spoken in natural Arabic (LLM rule)

### During Identity Flow:

* Must collect: Name → Doctor → Phone
* Must repeat back to user for confirmation

### After Verification:

* Full access to appointment + lookup tools
* Voucher validation restricted to valid users

---

## 📁 Project Structure

```
E-Dentist_realtime/
│
├── public/
│
├── src/
│   ├── components/simple-voice/
│   │   ├── VoiceAgentBootstrap.tsx
│   │   ├── SimpleVoiceConsole.tsx
│   │   └── AudioPulse.tsx
│   ├── contexts/LiveAPIContext.tsx
│   ├── hooks/useAnalyticsBridge.ts
│   ├── lib/genai-live-client.ts
│   ├── ai/dashboard/
│   └── App.tsx
│
├── server/
│   ├── index.js
│   ├── mcpClient.ts
│   ├── apiAdapter.ts     # NEW: Routes MCP Tools → API
│   ├── recordings/
│   │   ├── user_audio.wav
│   │   ├── agent_audio.wav
│   │   └── conversation_merged.wav
│   └── prisma/ (legacy)
│
├── mcp-server/
│   ├── src/index.ts
│   ├── dist/
│   └── tsconfig.json
│
└── README.md
```

---

## 🧪 Usage Examples

### Book Appointment (Arabic)

> "بدي أحجز تنظيف أسنان مع الدكتور أحمد يوم السبت الساعة عشرة"

The agent will:

1. Validate identity
2. Validate phone
3. Verify OTP
4. Call `list_doctors`
5. Call `create_appointment`
6. Confirm booking

### Cancel Appointment

> "احذف موعدي لو سمحت"

The agent:

1. Looks up user appointments
2. Ensures identity
3. Calls `cancel_appointment`
4. Confirms cancellation

---

## 🔐 Troubleshooting

### OTP not sent

Check:

```bash
ED_API_BASE_URL
```

### Tool errors

Ensure:

```bash
npm run build:mcp
npm run start:backend
```
