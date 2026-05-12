# User guide SKAVL

## Download 
Go to [releases](https://github.com/NTNUFrokostklubben/SKAVL/releases), select assets for the latest version, and download the compressed file (either for Windows or Linux). Extract the folder once it finishes downloading, then find a good location for it. 

## Running
Navigate to the extracted folder and run ```skavl.exe``` and select ```Allow``` when asked for network permissions.  

## Pages
- Home page
- New Project page
- Project Overview page
- Analysis View page
- Settings page

### Home page
- "Open former anomaly analysis" -> Opens file picker where the user can select the project to open.
- "Create new anomaly analysis" -> Navigates to the "New Project" page.

### New Project page
- Title input -> For entering the project's title/name
- "Aerial image folder" browse button -> Opens file picker where the user can select the folder for the aerial images.
- "Coverage SOSI" browse button -> Opens file picker where the user can select the SOSI coverage file.
- "Water polygon SOSI" browse button -> Opens file picker where the user can select the SOSI water polygon file. (Optional)
- "Create new project" button -> Opens file picker, creates a new project based on the set location, and navigates to Project Overview. 

### Project overview

- Table for "Project Details" -> displays information about:
  - Project name
  - Aerial image folder path
  - Coverage SOSI path
  - Water polygon SOSI path

-  Table for "Progress" -> displays information about:
   - Number of images in folder
   - Number of images analysed
   - Latest image analysed

- "Generate unclassified report" button -> 
  1. Generates an unclassified report
  2. Opens the file picker where the user can select the project to open 
  3. Saves the unclassified report file
  4. Closes the file picker and navigates back to the Project Overview page
  - (Is disabled if no analysis has run)

- "Generate classified report" button -> 
  1. Generates a classified report
  2. Opens the file picker where the user can select the project to open 
  3. Saves the classified report file
  4. Closes the file picker and navigates back to the Project Overview page
  - (Is disabled if no analysis has run)
 
- "Run anomaly analysis" button -> Starts the anomaly analysis and opens dialog. 
  - Progress bar and label -> How many images have been analysed.
  - "Stop Analysis" button -> Stops the analysis and navigates back to the overview page.

- "Classify images" button -> Navigates to the Analysis View page (Disabled if no analysis has run)

### Analysis View page

- Side bar:
  - Horizontal view button -> Sets the view mode to horizontal
  - Vertical view button -> Sets the view mode to vertical
  - Grid 2x2 view button -> Sets the view mode to a grid with 2x2 images
  - Grid 3x3 view button -> Sets the view mode to a grid with 3x3 images
  - Free view button -> Sets the view mode to free mode

- "Anomaly Classification" bar (bottom bar):
  - Slider for confidence threshold -> Sets the confidence level threshold for the images displayed in the view mode
  - Input field for confidence threshold -> Sets the confidence level threshold for the images displayed in the view mode
  - "Confirm Anomaly" button -> Opens dialog for confirming anomaly
  - Label for if the image is:
    - Unclassified
    - Confirmed: Anomaly
    - Confirmed: No Anomaly  
  - "Arrow back" button -> Sets the current image in view mode to the previous image 
  - Input field for current image -> Input field for current image, user can change the current image
  - Label for total images
  - "Arrow forward" button -> Sets the current image in view mode to the next image 

- Confirm Anomaly dialog:
  - Label for image name
  - Segmented button for "Anomaly" and "No Anomaly" (default) -> user selects if the current image is an anomaly or not
  - "Anomaly type" input field -> If the image has an anomaly, the user can select the anomaly type of the image or write their own (is saved)
  - "Cancel" button -> Cancel classifying anomaly and navigates back to Anomaly View page
  - "Confirm" button -> Confirms classifying anomaly (if it has anomaly type), saves the classification and navigates back to Anomaly View page

- "Remaining unclassified images: X" label -> Displays the current number of images with a confidence level over the current threshold that remain unclassified

#### View modes
- Current image is highlighted in red
- Can zoom in on each image
- **Horizontal view**:
  - Displays 5 images horizontally 
- **Vertical view**:
  - Displays 5 images vertically 
- **Grid 2x2 view**:
  - Displays 4 images:
    - Image 1 -> Top left
    - Image 2 -> Top right
    - Image 3 -> Bottom left (current and highlighted image)
    - Image 4 -> Bottom right
- **Grid 3x3 view**:
  - Displays 9 images:
    - Image 1 -> Top left
    - Image 1 -> Top middle
    - Image 2 -> Top right
    - Image 4 -> Middle left
    - Image 5 -> Middle middle (current and highlighted image)
    - Image 6 -> Middle right
    - Image 7 -> Bottom left 
    - Image 8 -> Bottom middle 
    - Image 9 -> Bottom right
- **Free view**
  - Displays 5 images (Current image + the 2 images before and after the current image)
  - Can select an image by ... and drag it around
  - TODO Matthew: Include latest changes

### Settings page
- "Language" Dropdown -> Dropdown for setting the language
  - System locale -> Sets the language to the user's system settings (Default)
  - English -> Sets the language to English
  - Norwegian -> Sets the language to Norwegian

- "Colour theme" Dropdown -> Dropdown for setting the colour theme
  - System mode -> Sets the colour theme to the user's system settings (Default)
  - Light mode -> Sets the colour theme to light mode
  - Dark mode-> Sets the colour theme to dark mode



## Navigate SKAVL

### Topbar
* Home -> Navigates to the home page if no project is open, to the project page if it is.
* File
    - Save -> Saves the opened project in the same location.
    - Save As -> Saves the opened project in the location set by the user.
    - New Project -> Navigates to the "New Project" page.
    - Open Project -> Opens file picker where the user can select the project to open.
    - Close Project -> Closes the current project and navigates to the home page.
    - Quit
* Edit
    - Settings -> Navigates to the settings page.
* Help 
    - About -> Opens a pop-up for information about the application and licenses.

### Bottom bar
- Label for displaying the current project opened (if there is one)
- Navigates to the home/project overview page when pressed