# Getting Started

![PictoPy Logo](static/asset/favicon.ico)

## Development Guide

This guide provides detailed instructions for setting up the PictoPy development environment, running the application, and understanding its architecture. Follow these steps to contribute to the project or customize it for your needs.

### Cloning the Repository

To get started, clone the PictoPy repository from GitHub:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/imxade/pictopyGSOC.git
   ```

2. **Navigate to the project directory:**
   ```bash
   cd pictopyGSOC
   ```

### Running the Application

PictoPy can be run in two main interfaces: Browser Interface and Native Interface.

#### Browser Interface

The Browser Interface allows you to run PictoPy as a web application accessible via a browser.

**Option 1: Using Docker Compose**

**Requirements:**
- Docker
- Docker Compose

**Steps:**

1. **Build and start the containers:**
   ```bash
   docker compose up
   ```
   This command will build the Docker image and start the container as specified in `compose.yaml`.

2. **Access the application:**
   Open your browser and go to `http://127.0.0.1:5000`.

**Option 2: Using Python Virtual Environment**

**Requirements:**
- Python 3.10 or higher
- Pip (Python package installer)

**Steps:**

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Run the application:**
   ```bash
   python main.py
   ```

3. **Access the application:**
   Open your browser and go to `http://127.0.0.1:5000`.

#### Native Interface

The Native Interface allows you to run PictoPy as a standalone application. However, this is not suitable for non-native environments like Replit, GitHub Codespaces, or IDx.

**Requirements:**
- Python 3.10 or higher
- Pip (Python package installer)

**Steps:**

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Build the native application:**
   ```bash
   python build.py
   ```

**Note:** The native interface may not work in environments that do not support graphical applications or where webview components are restricted.

### Project Architecture

PictoPy's architecture consists of several modular components, each responsible for specific aspects of the application:

- **Frontend:** Manages user interactions and displays media content using HTML, CSS, and JavaScript.
- **Backend:** A Flask-based server handles requests, processes data, and serves media.
- **Database:** SQLite is used for storing media metadata and classifications.
- **Media Processing:** Utilizes OpenCV and YOLOv8 for image processing and object detection.
- **Containerization:** Docker and Docker Compose are used for containerized deployment.
- **Packaging:** PyInstaller converts Python scripts into standalone executables.

### Support

If you encounter any issues or have questions, please open an issue on the [GitHub Issues page](../issues).

By following this detailed guide, you can set up the development environment for PictoPy, contribute to the project, and customize it to suit your needs. For more detailed information on specific features and functionalities, refer to the other pages in this wiki.

---