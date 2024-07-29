
### FrontEnd Design Overview

**Frontend Components:**
- **Navbar**: Contains navigation links and action buttons.
- **Main Content Area**: Displays media based on selected section.
- **Selection Mode**: Allows users to select multiple items for bulk actions.

---

### Navbar

1. **AI Tag Toggle**:
  - **Default**: Disabled
  - **Enabled**: Classify media by category. (will take long time in initial run)
  - **Disabled**: Groups by directory.
  - **Toggles routes**: between `/class` and `/directory`

2. **Images**
   - View images.
   - **Routes**: `/img/class`, `/img/directory`

3. **Videos**
   - View videos.
   - **Routes**: `/vid/class`, `/vid/directory`

4. **Hidden Files**
   - View all hidden files, including images and videos.
   - **Routes**: `/hidden/class`, `/hidden/directory`

5. **Trash**
   - View all trashed files and manage them.
   - **Routes**: `/trash/class`, `/trash/directory`

6. **Selection Mode Toggle**
  -  Switches to selection mode.
  - Once Selection mode is enabled,
    - Click to select Media or Group
    - Click again to deselect
  - **Actions**:
    - **Hide**: Moves selected items to hidden state.
    - **Delete**: Permanently removes selected items.
    - **To Trash**: Moves selected items to Trash.
    - **Restore**: Restores selected items from Trash.
    - **Unhide**: Restores visibility of hidden items.
---

### Visual Overview

```mermaid
graph TD
    Navbar[Navbar] -->|Images| Images[Images View]
    Navbar -->|Videos| Videos[Videos View]
    Navbar -->|Hidden Files| Hidden[Hidden Files View]
    Navbar -->|Trash| Trash[Trash View]
    Navbar -->|AI Tag Toggle| AITagToggle[AI Tag Toggle]

    Images -->|Group by Class/Directory| GroupBy[Group by Class/Directory]
    Videos -->|Group by Class/Directory| GroupBy
    Hidden -->|Group by Class/Directory| GroupBy
    Trash -->|Group by Class/Directory| GroupBy

    GroupBy -->|Select Items| SelectionMode[Selection Mode]
    SelectionMode -->|Hide| Hide[Hide Selected Items]
    SelectionMode -->|Delete| Delete[Delete Selected Items]
    SelectionMode -->|To Trash| ToTrash[Move to Trash]
    Trash -->|Restore| Restore[Restore Items]
    Hidden -->|Unhide| Unhide[Unhide Items]

    SelectionMode -->|Loading Spinner| Progress[Progress Indicator]
    AITagToggle -->|Enable/Disable AI Tagging| AITag[AI Tagging]
```

