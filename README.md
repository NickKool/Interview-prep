# Interview Prep

An interactive platform designed to prepare for frontend developer technical interviews. The application provides a structured learning system featuring various widget types to test knowledge of JavaScript and other web technologies.

## Deploy

https://interview-prep-project.netlify.app/

## Demo Video

https://youtu.be/tDoMy4KRH0U

## Key Achievements

We built an educational platform entirely from scratch while mastering React along the way. Our team successfully grasped the technology quickly and established a solid architecture. Throughout the process, we implemented a code review culture and maintained clear communication: regular sync-ups and agile planning helped us meet deadlines without compromising on quality. As a result, we delivered a production-ready interview preparation app rather than just a simple learning project.

## Team

- [Kolya](https://github.com/NickKool) - [Dev Log](development-notes/NickKool/)
- [Lesha](https://github.com/JesterAV) - [Dev Log](development-notes/JesterAV/)
- [Misha](https://github.com/Bulbashok) - [Dev Log](development-notes/bulbashok/)

## Project Board

We used GitHub Projects to manage tasks and track development progress. All tasks were distributed via the project board, enabling efficient team coordination.

**[Link to the Project Board](https://github.com/users/Bulbashok/projects/1/views/1?reload=1)**

![Project board in GitHub Projects with team tasks](development-notes/image.png)

## PRs with Code Review

As part of our development workflow, we conducted thorough code reviews. Here are the most insightful PRs:

### [PR #6: Page title](https://github.com/Bulbashok/interview-prep/pull/6)

**Author:** bulbashok  
**Reviewer:** NickKool  
**Key Comments:**

- Highlighted the effective use of `react-helmet-async` for the asynchronous environment.
- Praised the architectural choice: title management logic is neatly encapsulated in a single place.
- Verified the correctness of the props interface and conditional rendering for descriptions.

### [PR #27: i18n Integration](https://github.com/Bulbashok/interview-prep/pull/27)

**Author:** JesterAV  
**Reviewer:** NickKool  
**Key Comments:**

- Fixed the data type for the title key in the Russian localization.
- Recommended adding the langBtn key to the resources and the i18nKeys constants object.
- PR Size: 56 lines of code.

### [PR #47: Dashboard](https://github.com/Bulbashok/interview-prep/pull/47)

**Author:** NickKool  
**Reviewer:** JesterAV  
**Key Comments:**

- Fixed typos in the codebase.
- Recommended adding an id to History to prevent issues with history updates.
- Received 7 constructive comments aimed at code optimization.

### [PR #45: Global Error Handling (Toast system)](https://github.com/Bulbashok/interview-prep/pull/45)

**Author:** NickKool  
**Reviewer:** Team  
**Key Features:**

- Implemented using React-Hot-Toast.
- Global error catching at the main application level.
- Developed a centralized notification system.
- Submitted for review backed by comprehensive documentation.

## Meeting Notes

All decisions were made during regular team meetings and in our team chat. Detailed meeting notes are available in the `development-notes/` folder:

- **[2026-02-19](development-notes/Meeting%20Notes%20-%202026-02-19.md)** - Defining the project stack and tools
- **[2026-02-20](development-notes/Meeting%20Notes%20-%202026-02-20.md)** - Task distribution and design approval
- **[2026-03-01](development-notes/Meeting%20Notes%20-%202026-03-01.md)** - Progress review and task redistribution
- **[2026-03-02](development-notes/Meeting%20Notes%20-%202026-03-02.md)** - Discussing Firebase integration
- **[2026-03-10](development-notes/Meeting%20Notes%20-%202026-03-10.md)** - Project board update and i18n integration
- **[2026-03-11](development-notes/Meeting%20Notes%20-%202026-03-11.md)** - Implementing Global Error Handling
- **[2026-03-16](development-notes/Meeting%20Notes%20-%202026-03-16.md)** - Discussing Protected Routes, Library page, and Quiz architecture
- **[2026-03-18](development-notes/Meeting%20Notes%20-%202026-03-18.md)** - Implementing drag & drop functionality

## Video Step by Step: 404, Spinner, Try-Catch

https://youtu.be/EIHs8nL0cLQ

## Quick Start

### Prerequisites

- Node.js 18+
- npm 9+

### Installation & Setup

```bash
# 1. Clone the repository
git clone https://github.com/Bulbashok/interview-prep.git
cd interview-prep

# 2. Install dependencies
npm install

# 3. Create an environment file
cp .env.example .env

# 4. Fill in the .env file with your Firebase keys (see below)

# 5. Start the development server
npm run dev
```

The application will be available at `http://localhost:7777/`.

### Available Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Starts the development server (Vite) |
| `npm run build` | Builds the application for production |
| `npm run preview` | Previews the production build locally |
| `npm run lint` | Runs the ESLint check |
| `npm run test` | Runs the test suite (Vitest) |

## Environment Variables

The project uses Firebase for authentication and data storage. To run the project, you need to create a project in the [Firebase Console](https://console.firebase.google.com/) and populate the `.env` file:

```env
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project_id.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=your_project_id
VITE_FIREBASE_STORAGE_BUCKET=your_project_id.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_messaging_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id
```

A template detailing all environment variables can be found in `.env.example`.

