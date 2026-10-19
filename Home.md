<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>LUNA — Offline-First eBook Reader &amp; Audiobook Companion</span></h1><p><span>Welcome to the official </span><strong><span>LUNA Project Wiki</span></strong><span>!</span></p><p><span>LUNA is a software project designed to make reading PDF eBooks and listening to their content easier through a clean, library-based interface. The project follows an </span><strong><span>offline-first approach</span></strong><span>, using local storage for imported books and a local database to manage book information.</span></p><p><span>The goal is to build a reliable reading and listening experience while learning how frontend applications, backend APIs, databases, and document processing work together.</span></p><h2><span>🎯 Project Objectives</span></h2><ul><li><p><span>📚 Import and organize PDF eBooks.</span></p></li><li><p><span>📖 Read imported PDF documents.</span></p></li><li><p><span>🔊 Listen to available PDF text using browser-based text-to-speech.</span></p></li><li><p><span>🗄️ Store book metadata in a local SQLite database.</span></p></li><li><p><span>⚙️ Process requests through a Python FastAPI backend.</span></p></li><li><p><span>💻 Provide a web interface built with React, TypeScript, and Vite.</span></p></li><li><p><span>🔒 Keep the initial application focused on local use and avoid paid APIs.</span></p></li><li><p><span>📘 Document the code and architecture so the project can be understood, maintained, and improved.</span></p></li></ul><h2><span>🧰 Technology Stack</span></h2>
Component | Technology | Purpose
-- | -- | --
Frontend | React | User interface
Programming language | TypeScript | Frontend application logic
Frontend tooling | Vite | Development server and build tooling
Backend | Python + FastAPI | API endpoints and application logic
Database | SQLite | Local storage of book metadata
PDF processing | pypdf | Reading PDF metadata and extracting text
Narration | Browser Speech Synthesis | Reading extracted text aloud
Version control | Git + GitHub | Source code, collaboration, and documentation

<p><span>Actual filenames and paths may change as the project develops. Refer to the repository tree for the authoritative structure.</span></p><h2><span>🔄 Example: Importing and Reading a PDF</span></h2><ol start="1"><li><p><span>The user selects a PDF in the frontend.</span></p></li><li><p><span>The frontend sends the file to a backend API endpoint.</span></p></li><li><p><span>The backend validates the upload and processes the PDF.</span></p></li><li><p><span>The PDF is stored locally, and its metadata is registered in SQLite.</span></p></li><li><p><span>The frontend requests the library data and displays the book.</span></p></li><li><p><span>When reading or narration is requested, the application obtains the relevant PDF or extracted page text.</span></p></li><li><p><span>Browser Speech Synthesis reads the available text aloud when narration is supported.</span></p></li></ol><p><span>This flow explains the main architecture. The exact endpoint names and implementation details should be confirmed against the current source code.</span></p><h2><span>🔐 Security and Privacy</span></h2><ul><li><p><span>Imported books are intended to be stored locally in the development setup.</span></p></li><li><p><span>Do not commit passwords, developer access codes, signing secrets, or </span><code><span>.env</span></code><span> files to GitHub.</span></p></li><li><p><span>Use </span><code><span>.env.example</span></code><span> only for documenting configuration variable names and placeholder values.</span></p></li><li><p><span>A developer-only access gate is not equivalent to complete user authentication or authorization.</span></p></li><li><p><span>Do not expose a locally hosted backend directly to the public internet without an appropriate security review.</span></p></li></ul><h2><span>📘 Learning and Documentation</span></h2><p><span>LUNA is also a learning project. Understanding how the code works is as important as making the application run.</span></p><p><span>The documentation should explain:</span></p><ul><li><p><span>The purpose of each important source file.</span></p></li><li><p><span>How functions and components work.</span></p></li><li><p><span>How data moves between the frontend, backend, and database.</span></p></li><li><p><span>How API requests and responses are structured.</span></p></li><li><p><span>How PDF import, text extraction, and narration operate.</span></p></li><li><p><span>How to reproduce and troubleshoot errors.</span></p></li><li><p><span>Which features are implemented, incomplete, or planned.</span></p></li></ul><p><span>See the project's </span><a href="https://github.com/mdxsuhail/luna/tree/main/docs/learning-guide"><span>Learning Guide</span></a><span> for the source-controlled documentation.</span></p><h2><span>🛠️ Troubleshooting</span></h2><p><strong><span>Frontend cannot connect to the backend</span></strong></p><ul><li><p><span>Confirm the FastAPI server is running.</span></p></li><li><p><span>Check the backend URL configured in the frontend.</span></p></li><li><p><span>Inspect the browser developer console and network requests.</span></p></li></ul><p><strong><span>PDF import fails</span></strong></p><ul><li><p><span>Confirm that the selected file is a supported PDF.</span></p></li><li><p><span>Check the backend terminal for validation or parsing errors.</span></p></li><li><p><span>Check configured upload limits and local storage permissions.</span></p></li></ul><p><strong><span>Narration does not start</span></strong></p><ul><li><p><span>Confirm that the PDF contains extractable text.</span></p></li><li><p><span>Check browser speech support and available voices.</span></p></li><li><p><span>Check the browser console and backend logs.</span></p></li></ul><p><strong><span>A book does not appear in the library</span></strong></p><ul><li><p><span>Confirm that the import request succeeded.</span></p></li><li><p><span>Check the book-list API response.</span></p></li><li><p><span>Confirm the database path used by the running backend.</span></p></li></ul><h2><span>🗺️ Future Development</span></h2><p><span>Potential improvements include:</span></p><ul><li><p><span>Better reading-position persistence.</span></p></li><li><p><span>More robust chapter and section extraction.</span></p></li><li><p><span>Improved PDF navigation and accessibility.</span></p></li><li><p><span>More reliable narration progress and playback controls.</span></p></li><li><p><span>Import and transfer workflows using USB, Wi-Fi, or removable storage.</span></p></li><li><p><span>Optional integration with a dedicated LUNA hardware device.</span></p></li><li><p><span>Expanded automated tests and line-by-line learning documentation.</span></p></li></ul><p><span>These are development directions, not promises that the features already exist.</span></p><h2><span>👨‍💻 Repository</span></h2><p><strong><span>GitHub:</span></strong><span> </span><a href="https://github.com/mdxsuhail/luna"><span>https://github.com/mdxsuhail/luna</span></a></p><p><span>LUNA is an evolving project. The repository's current source code is the authority for implementation details, while this Wiki serves as a guide to understanding the project.</span></p><p><br></p></body></html><!--EndFragment-->
</body>
</html># LUNA — Offline-First eBook Reader & Audiobook Companion

Welcome to the official **LUNA Project Wiki**!

LUNA is a software project designed to make reading PDF eBooks and listening to their content easier through a clean, library-based interface. The project follows an **offline-first approach**, using local storage for imported books and a local database to manage book information.

The goal is to build a reliable reading and listening experience while learning how frontend applications, backend APIs, databases, and document processing work together.

## 🎯 Project Objectives

- 📚 Import and organize PDF eBooks.
- 📖 Read imported PDF documents.
- 🔊 Listen to available PDF text using browser-based text-to-speech.
- 🗄️ Store book metadata in a local SQLite database.
- ⚙️ Process requests through a Python FastAPI backend.
- 💻 Provide a web interface built with React, TypeScript, and Vite.
- 🔒 Keep the initial application focused on local use and avoid paid APIs.
- 📘 Document the code and architecture so the project can be understood, maintained, and improved.

## 🧰 Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | React | User interface |
| Programming language | TypeScript | Frontend application logic |
| Frontend tooling | Vite | Development server and build tooling |
| Backend | Python + FastAPI | API endpoints and application logic |
| Database | SQLite | Local storage of book metadata |
| PDF processing | pypdf | Reading PDF metadata and extracting text |
| Narration | Browser Speech Synthesis | Reading extracted text aloud |
| Version control | Git + GitHub | Source code, collaboration, and documentation |

## 🏗️ How LUNA Works

At a high level, the application has three main parts:

1. **Frontend:** Displays the interface and handles user interactions.
2. **Backend:** Receives API requests, processes PDF operations, and communicates with the database.
3. **Local storage:** Stores imported PDF files and book metadata.

```text
                 USER
                  |
                  v
       React + TypeScript Frontend
             localhost:5173
                  |
           HTTP API requests
                  |
                  v
          FastAPI Backend
             127.0.0.1:8000
             /           \
            v             v
       SQLite DB       PDF Storage
       Book metadata   PDF documents
            |
            v
     Extracted PDF text
            |
            v
    Browser Speech Synthesis
```

The browser's speech engine generates narration from text supplied by the application. This does not mean LUNA currently creates or stores a separate audiobook audio file.

## ✨ Current Features

The following describes the intended current implementation. Check the source code and latest project changes before treating every feature as verified.

- **PDF library:** View and manage imported books through the application interface.
- **PDF import:** Send a PDF to the backend for validation and registration.
- **Local database:** Store book details in SQLite.
- **PDF reading:** Open a registered PDF in the reading interface.
- **Text extraction:** Extract text from supported PDF pages using the backend.
- **Browser narration:** Use the browser's Speech Synthesis capability to read available text aloud.
- **Playback controls:** Control supported narration actions through the interface.
- **Developer-only pages:** Certain diagnostic or configuration pages may require developer access.

## ⚠️ Known Limitations

LUNA is actively being developed. The following capabilities should not be assumed to exist unless they are implemented and tested in the source code:

- OCR for scanned PDFs that contain only images.
- Guaranteed narration quality for every PDF layout or language.
- Persistent reading progress across application restarts.
- Accurate audiobook duration and true audio seeking.
- Automatically generated audiobook audio files.
- Fully persistent server-side playlists.
- Physical ESP32 hardware integration as a requirement for the initial software version.
- Cloud synchronization across devices.

Browser narration depends on browser support, available voices, and the text extracted from the PDF. Some scanned, encrypted, malformed, or complex-layout documents may not work as expected.

## 🚀 Getting Started

### Prerequisites

Install the following software:

- Node.js and npm
- Python
- Git
- A modern web browser

### 1. Open the project

Clone the repository:

```bash
git clone https://github.com/mdxsuhail/luna.git
cd luna
```

### 2. Start the backend

Open a terminal in the project directory:

```bash
cd backend
```

Create a virtual environment if one does not already exist:

```bash
python -m venv .venv
```

Activate it in Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Install backend dependencies using the project's dependency file, if present. For example, if `requirements.txt` exists:

```bash
pip install -r requirements.txt
```

Start the API:

```bash
python -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

Keep this terminal running.

### 3. Start the frontend

Open a second terminal in the project root, then enter the frontend directory if the project has one:

```bash
cd frontend
npm install
npm run dev
```

Use the local URL printed by Vite, commonly `http://localhost:5173`.

**Note:** Follow the actual folder structure and dependency files in the current repository. If the frontend files are in the root instead of a `frontend` folder, run the npm commands in the directory containing `package.json`.

## 📂 Important Project Areas

| Area | Responsibility |
|---|---|
| Frontend application | Pages, navigation, shared state, and user interactions |
| API client code | Sends requests from the frontend to FastAPI |
| `backend/main.py` | Defines backend routes and application lifecycle |
| `backend/database.py` | Initializes and accesses the SQLite database |
| `local-data/database/` | Local database storage |
| `local-data/books/` | Imported PDF storage |
| `docs/learning-guide/` | Project learning and code-explanation documentation |

Actual filenames and paths may change as the project develops. Refer to the repository tree for the authoritative structure.

## 🔄 Example: Importing and Reading a PDF

1. The user selects a PDF in the frontend.
2. The frontend sends the file to a backend API endpoint.
3. The backend validates the upload and processes the PDF.
4. The PDF is stored locally, and its metadata is registered in SQLite.
5. The frontend requests the library data and displays the book.
6. When reading or narration is requested, the application obtains the relevant PDF or extracted page text.
7. Browser Speech Synthesis reads the available text aloud when narration is supported.

This flow explains the main architecture. The exact endpoint names and implementation details should be confirmed against the current source code.

## 🔐 Security and Privacy

- Imported books are intended to be stored locally in the development setup.
- Do not commit passwords, developer access codes, signing secrets, or `.env` files to GitHub.
- Use `.env.example` only for documenting configuration variable names and placeholder values.
- A developer-only access gate is not equivalent to complete user authentication or authorization.
- Do not expose a locally hosted backend directly to the public internet without an appropriate security review.

## 📘 Learning and Documentation

LUNA is also a learning project. Understanding how the code works is as important as making the application run.

The documentation should explain:

- The purpose of each important source file.
- How functions and components work.
- How data moves between the frontend, backend, and database.
- How API requests and responses are structured.
- How PDF import, text extraction, and narration operate.
- How to reproduce and troubleshoot errors.
- Which features are implemented, incomplete, or planned.

See the project's [[Learning Guide](https://github.com/mdxsuhail/luna/tree/main/docs/learning-guide)](https://github.com/mdxsuhail/luna/tree/main/docs/learning-guide) for the source-controlled documentation.

## 🛠️ Troubleshooting

**Frontend cannot connect to the backend**

- Confirm the FastAPI server is running.
- Check the backend URL configured in the frontend.
- Inspect the browser developer console and network requests.

**PDF import fails**

- Confirm that the selected file is a supported PDF.
- Check the backend terminal for validation or parsing errors.
- Check configured upload limits and local storage permissions.

**Narration does not start**

- Confirm that the PDF contains extractable text.
- Check browser speech support and available voices.
- Check the browser console and backend logs.

**A book does not appear in the library**

- Confirm that the import request succeeded.
- Check the book-list API response.
- Confirm the database path used by the running backend.

## 🗺️ Future Development

Potential improvements include:

- Better reading-position persistence.
- More robust chapter and section extraction.
- Improved PDF navigation and accessibility.
- More reliable narration progress and playback controls.
- Import and transfer workflows using USB, Wi-Fi, or removable storage.
- Optional integration with a dedicated LUNA hardware device.
- Expanded automated tests and line-by-line learning documentation.

These are development directions, not promises that the features already exist.

## 👨‍💻 Repository

**GitHub:** https://github.com/mdxsuhail/luna

LUNA is an evolving project. The repository's current source code is the authority for implementation details, while this Wiki serves as a guide to understanding the project.