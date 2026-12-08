# QA Workflow Automation – Chrome Extension

**An AI-powered Chrome extension that simplifies QA workflows through automated bug reporting, media capture, and seamless issue tracking.**

The extension brings together visual evidence collection, voice-based issue descriptions, locally hosted LLM processing, and project management integrations to streamline the bug reporting process.

---

## Features

### Visual Evidence Capture
- Screenshot capture for documenting UI issues.
- Screen recording to demonstrate bugs and unexpected behavior.
- Audio recording for voice-based issue descriptions.
- Visual annotation to highlight problematic interface elements.

### AI-Powered Bug Reporting
- Integration with **Ollama** for locally hosted LLM inference.
- Generation of structured bug reports from voice transcripts.
- Automated organization of testing observations into readable reports.
- Local AI processing to support data privacy.

### Report Export & Issue Tracking
- Export structured bug reports to Microsoft Word (`.docx`).
- Direct Jira ticket creation from the extension.
- Direct ClickUp task creation from the extension.
- Streamlined reporting without switching between multiple tools.

### Chrome Extension
- Built using Chrome Extension Manifest V3.
- Browser permission management.
- Media recording and capture workflows.
- Integration with external APIs.

---

## Workflow

```mermaid
flowchart TD
    A["QA Testing"] --> B["Capture Evidence"]
    B --> C["Screenshot / Screen Recording"]
    B --> D["Audio Recording"]
    D --> E["Voice Transcript"]
    E --> F["Ollama – Local LLM"]
    F --> G["Structured Bug Report"]
    G --> H["Export to Word"]
    G --> I["Create Jira Ticket"]
    G --> J["Create ClickUp Task"]
```

---

## Tech Stack

| Category | Technologies |
|---|---|
| Browser Extension | Chrome Extensions, Manifest V3 |
| AI & LLM | Ollama, Local LLM |
| Integrations | Jira API, ClickUp API |
| Media Capture | Screenshots, Screen Recording, Audio Recording |
| Documentation | Microsoft Word (.docx) |

---

## Privacy

Privacy is a key consideration in the project's AI architecture.

- Uses a locally hosted LLM through Ollama for bug report generation.
- Reduces dependence on external AI processing services.
- Supports local processing of voice transcripts.

*Note: Jira and ClickUp integrations communicate with their respective external services.*

---

## Getting Started

### Prerequisites

- Google Chrome
- [Ollama](https://ollama.com/)
- A compatible LLM model installed locally
- Jira and/or ClickUp API credentials for issue tracking

### Installation

1. Clone the repository:

   ```bash
   git clone <repository-url>
   ```

2. Navigate to the project directory:

   ```bash
   cd <project-directory>
   ```

3. Configure the required API credentials and Ollama settings.

4. Start Ollama and ensure your selected model is available.

5. Open Chrome and navigate to:

   ```text
   chrome://extensions/
   ```

6. Enable **Developer mode**.

7. Click **Load unpacked** and select the extension's project folder.

8. Pin the extension to your Chrome toolbar.

---

## Future Enhancements

- AI-powered bug severity and priority classification.
- Automated reproduction step generation.
- Additional project management integrations.
- Customizable bug report templates.
- Enhanced evidence management.

---

## Project Objective

To improve software testing efficiency by reducing manual bug documentation, leveraging local AI capabilities, and connecting QA workflows directly with development and project management tools.

