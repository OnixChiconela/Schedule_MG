Scheuor

AI-Enhanced Real-Time Collaboration Platform

Scheuor is a collaboration and productivity platform designed to bring communication, teamwork, and AI-assisted workflows into a unified workspace.

It combines real-time messaging, video communication, collaborative spaces, and AI-powered assistance to help teams communicate and work more effectively.

Overview

Scheuor explores how real-time communication and artificial intelligence can improve the way people collaborate.

The platform provides shared workspaces where users can communicate, organize teams, participate in video calls, and interact with AI-assisted tools.

The application is built with Next.js and TypeScript, integrating with an external backend API and real-time communication services.

Key Features

Real-Time Collaboration

* Create collaboration spaces and invite members.
* Manage workspace membership and roles.
* Real-time messaging using Socket.IO.
* Chat visibility and permission management.
* Schedule messages for future delivery.

Video Communication

* Peer-to-peer video calls using WebRTC.
* Real-time participant management.
* Microphone and camera controls.
* Call signaling through Socket.IO.
* AI-assisted meeting interactions.

AI-Powered Assistance

* AI-assisted chat responses.
* Conversation summarization.
* Audio transcription workflows.
* AI-generated suggestions and responses.
* Context-based assistance during video calls.

Team Workspaces

* Create and manage teams.
* Invite and manage team members.
* Role-based collaboration controls.
* Encrypted team information and messaging mechanisms using Libsodium.

Productivity Tools

* Calendar and event management.
* Task and project organization.
* Smart Notes with customizable folders.
* Personalized workspace settings.

Subscription Management

* Subscription plan integration.
* PayPal subscription approval workflow.
* Account and plan-related interactions.

Architecture

Scheuor uses a modular Next.js application structure, separating pages, reusable components, API integrations, and application state.

The frontend communicates with an external backend through HTTP requests and Socket.IO connections.

src/
└── app/
    ├── api/
    │   ├── actions/
    │   │   ├── AI/
    │   │   ├── auth/
    │   │   ├── collaboration/
    │   │   ├── notifications/
    │   │   ├── paypal/
    │   │   ├── teams/
    │   │   └── user/
    │   └── api.ts
    │
    ├── components/
    │   ├── collaboration/
    │   ├── teams/
    │   ├── calendar/
    │   ├── tasks/
    │   ├── smart/
    │   └── navbars/
    │
    ├── context/
    │   ├── UserContext.tsx
    │   ├── NotificationContext.tsx
    │   └── ws/
    │
    ├── collaboration-space/
    ├── team-space/
    ├── calendar/
    ├── tasks/
    ├── smart/
    ├── dashboard/
    ├── notifications/
    └── page.tsx

System Integration

Frontend and Backend Communication

Axios is used to communicate with the external backend API. The application includes authentication interceptors and access-token refresh handling.

Real-Time Communication

Socket.IO handles real-time events for notifications, collaboration chats, and video-call signaling.

Video Communication

WebRTC, through Simple Peer, establishes peer-to-peer media connections between participants.

AI Integration

AI-related operations are delegated to backend endpoints, including text generation, conversation assistance, summarization, and audio transcription workflows.

Data Protection

Libsodium is used for cryptographic operations involving team information and message data.

Technology Stack

Technology	Purpose
Next.js 15	Application framework
React 18	User interface
TypeScript	Type safety
Tailwind CSS 4	Styling
Axios	HTTP communication
Socket.IO Client	Real-time communication
WebRTC	Peer-to-peer video communication
Simple Peer	WebRTC connection management
Libsodium	Cryptographic operations
Hugging Face integration	AI-powered functionality
Zustand	State management
Framer Motion	UI animations
React Big Calendar	Calendar interface
DND Kit	Drag-and-drop interactions
Three.js	3D interface components
PayPal	Subscription integration

Getting Started

Prerequisites

* Node.js
* npm
* Access to the Scheuor backend API
* A compatible WebSocket server

Installation

Clone the repository:

git clone https://github.com/OnixChiconela/Scheuor.git
cd Scheuor

Install dependencies:

npm install

Environment Configuration

Create a .env.local file in the project root.

NEXT_PUBLIC_FIND_BACKEND=http://localhost:8050/api
NEXT_PUBLIC_WS=http://localhost:8050
NEXT_PUBLIC_BASE_URL=http://localhost:3000
NEXT_PUBLIC_GA_TRACKING_ID=

Update the URLs to match your backend and deployment environment.

The NEXT_PUBLIC_ variables are exposed to the browser. Never store private API keys, passwords, or backend secrets in these variables.

Run Development Server

npm run dev

Open http://localhost:3000 in your browser.

Production Build

npm run build
npm run start

Available Scripts

Command	Description
npm run dev	Start development server
npm run build	Create production build
npm run start	Start production server
npm run lint	Run linting command

Current Implementation Notes

* The frontend depends on an external backend for authentication, collaboration data, AI operations, and subscription workflows.
* Calendar, task, and Smart Notes data currently use browser local storage.
* Real-time functionality requires the corresponding backend WebSocket services.
* Video calls require browser media permissions and compatible network connectivity.
* AI functionality depends on backend integrations and available AI services.

Future Improvements

* Expand automated testing coverage.
* Improve real-time connection configuration and reliability.
* Extend persistent storage and synchronization for productivity tools.
* Improve API error handling and application state management.
* Strengthen authentication and security practices.
* Expand AI-assisted collaboration workflows.

Author

Jose Chiconela

GitHub

Portfolio
