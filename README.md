MED-AI Radiology
MED-AI Radiology is a locally hosted web application designed to support radiology workflows. It integrates locally running AI models through Ollama to assist with medical image analysis and draft report generation. 
The application provides tools for managing patients, imaging studies, reviewing AI-generated reports, editing findings, and exporting reports as PDF files.

Features
- **AI-Assisted Analysis:** Uses locally hosted Ollama vision models.
- **Multiple Imaging Types:** Supports X-ray, CT, and MRI image uploads.
- **PDF Support:** Upload and work with PDF documents.
- **Report Generation:** Generate draft radiology findings and impressions.
- **Report Editing:** Preview, edit, and save generated reports.
- **PDF Export:** Download reports as PDF documents.
- **User Authentication:** Login and logout functionality.
- **Role-Based Access:** Admin and standard user roles.
- **Admin Management:** Administrators can manage user accounts.
- **Local Database:** SQLite database for application data.
- **Local Deployment:** Runs on your computer or local network.

## Technology Stack

- Python
- FastAPI
- SQLite
- Ollama
- Qwen3-VL 2B
- Qwen3 1.7B
- HTML, CSS, and JavaScript

 AI Models
The application is configured to use:

| Model | Purpose |
|---|---|
| qwen3-vl:2b | Vision and image-related tasks |
| qwen3:1.7b | Text and report generation |

Install the models using:

bash
ollama pull qwen3-vl:2b
ollama pull qwen3:1.7b

Make sure Ollama is installed and running before starting the application.

Installation
1. Clone the repository
bash
git clone https://github.com/YOUR-USERNAME/MED-AI-Radiology.git

2. Enter the project directory
bash
cd MED-AI-Radiology


3. Create a virtual environment

bash
python -m venv venv


Activate it on Windows:
bash
venv\Scripts\activate


4. Install dependencies
bash
pip install -r requirements.txt


5. Install Ollama models
bash
ollama pull qwen3-vl:2b
ollama pull qwen3:1.7b

6. Start the application
On Windows, run:
start.bat


Open your browser:
http://0.0.0.0:8000


## User Roles
**Admin**
- Manage user accounts.
- Access application management features.
- Review radiology studies and reports.

**Standard User**
- Access permitted application features.
- Manage assigned studies.
- Generate and edit draft reports.



MED-AI Radiology is an experimental AI-assisted software project.
AI-generated findings and reports are drafts only. They may contain inaccurate or incomplete information and must be reviewed, corrected, and approved by a qualified radiologist.


## Security and Privacy
The application is designed for local deployment using Ollama and SQLite. Actual privacy and security depend on deployment configuration, network access, authentication, and system administration. 
Do not expose the application to the public internet without appropriate security controls.

## Project Status

Development in progress.


---

**Developed as a local AI-assisted radiology workflow project.**
