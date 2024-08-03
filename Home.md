# End-User Guide

## Where to Get the Executables:

### Released Candidates:
- **Location:**
  - Navigate to the **Releases** section of the [repository](https://github.com/imxade/pictopyGSOC/releases).
- **Details:**
  - This section contains stable versions of the application.
  - Download the desired release by clicking on the relevant version.
  - Extract the downloaded zip file to access the executable files.

### Bleeding Edge Candidates:
- **Location:**
  - Navigate to the **Actions** section of the repository.
- **Details:**
  - This section contains the latest builds, which may include new features and bug fixes.
  - Click on the latest (topmost) action in the list.
  - Scroll down to find a download icon (often labeled as "Artifacts").
  - Click on the download icon to download a zip file.
  - Extract the zip file to access the executable files.

---

## Executing the Application

### General Instructions:
- Once you have the executable files, simply run them to start the application.

### Note for Windows Users:
- **False Positive Detection:**
  - Windows Defender may falsely detect the executable as a Trojan. This is a known issue, as detailed [here](https://github.com/imxade/pictopyGSOC/issues/39).
  - To proceed, you need to allow this threat in Windows Defender.
  - Once allowed, you can execute the application.

### Successful Execution:
- Upon successful execution, you should see the gallery interface with a navigation bar.
- Hovering over the icons in the navigation bar will display tooltips explaining their functions.

## Enabling AI Tagging:

- **Navigation:**
  - The leftmost icon on the navigation bar is the toggle for AI tags. Hover over it to verify.
- **First-Time Use:**
  - Clicking this icon for the first time will initiate a processing task for all media under the home directory. This can take some time.
  - To avoid waiting, click the icon again to toggle AI tags off, and browse the gallery while the processing continues in the background.

## Resetting the App:

- **When Needed:**
  - Resetting the app is generally unnecessary, but the option is available if needed.
- **How to Reset:**
  - Simply delete the `.pictopy` directory from your home directory.
  - This will reset the app to its default state.

---

Following these steps will help you get started with the application, enable AI tagging, and reset the app if necessary. For any issue or query, visit [Issues]() or [Discussions]()