

# Get Started with AzMailer

## Requirements

- **AzMailer**: [Download AzMailer](https://download.obynt.com/azmailer/azmailer.zip)
- **.NET Runtime**: [Download .NET Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-8.0.8-windows-x64-installer) (by default installed on Windows 11)
- **WebView Runtime**: [Download WebView Runtime](https://msedge.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/05e60450-4888-45df-a717-74150a661bcd/Microsoft.WebView2.FixedVersionRuntime.128.0.2739.79.x64.cab) (by default installed on Windows 11)

## Installation Steps

1. Install the **.NET Runtime** and **WebView Runtime**.
2. Extract the downloaded AzMailer zip file.
3. Create a shortcut to `azmailer.exe` on your desktop.
4. On the first launch, the software will automatically create a database and default settings at `%userprofile%\AppData\Local\azmailer\DB`.
5. A workflow pool folder will be created at `%userprofile%\AppData\Local\azmailer\pool\AzMailer`.
6. A PDF printer named "AzMailer" will be set up, and the output will be saved to `%userprofile%\AppData\Local\azmailer\pool\AzMailer`.

## Multi-User Setup

To allow multiple users to work with the same database across different computers:

1. Move the database to a shared folder.
2. Edit the `path.json` file located in the installation directory at `AzMailer\Environment\path.json`.
3. Update the path in the JSON file to the new shared database location.

## Workflow Configuration

AzMailer workflows automate the sequence of actions when files are added to the pool.

### Creating a Workflow:

1. Open the **Workflow Profile Wizard**.
2. **Name**: Assign a unique name to the workflow.
3. **Pool**: Select the folder where files will be processed. Files from this folder will enter the workflow.
4. **Username and Password**: Required if the pool folder is access-protected.
5. **Search Pattern**: Define the file types to process (e.g., `*.*` for all files, `*.pdf` for PDFs only, `any?name.csv` for specific filenames).
6. **Target**: Assign profiles for different users if multiple people share the database.
7. **Note**: Add a description (optional, no functional impact).
8. **Active**: Check this box to enable the workflow. If unchecked, the workflow will be inactive.

### Workflow Commands

AzMailer commands are written in JSON format. For example, to print a file:

```json
[{
  "Print": {}
}]
```

To perform multiple actions, separate commands with a comma:

```json
[{
  "Copy": {},
  "Print": {}
}]
```
## Actions

***

### Renaming Files

You can rename files based on predefined rules using either fixed names or variables.

- **Valid Parameters**: `Active`, `Profile`, `Target`, `Preview`, `Source`, `NewName`, `Note`

Static name example:

```text
Invoice.pdf
```

Dynamic name example:

```text
%HH%-%mm%-%filename%.pdf
```

This would result in `1010-30-originalname.pdf`.

Available variables:
- `%yyyy%`: Year
- `%MM%`: Month
- `%dd%`: Day
- `%HH%`: Hour
- `%mm%`: Minute
- `%ss%`: Second
- `%fff%`: Millisecond
- `%filename%`: Original filename
- `%extension%`: File extension
- `%filenamewithoutextension%`: Filename without extension

### PDF Editing

Merge PDFs, insert images, and add text.

- **Valid Parameters**: `Active`, `Profile`, `Target`, `Preview`, `Source`, `NewName`, `Note`

- **Position X Y**: Specify the horizontal (X) and vertical (Y) positions of the text or image on the page.
- **ScaleX/ScaleY**: Scale the object horizontally (width) and vertically (height).
- **Pages**: Define the pages on which changes apply (e.g., all pages `~`, or specific pages `2,4`).
- **Font**: Set the font color and size. For example, `252, 0, 0, 12` (RGB and size).
- **Stamp**: Apply a PDF, image, or text as a stamp.

### XRechnung

Create and validate XRechnungen according to current standards.

- **Valid Parameters**: `Active`, `Profile`, `Target`, `Preview`, `Source`, `XRechnung`, `Note`

### File Copying

Automate file copying to local directories or network locations.

- **Valid Parameters**: `Active`, `Profile`, `Target`, `Preview`, `Source`, `Copying`, `Note`

### Email Sending

Send files via SMTP with customizable email limits (e.g., emails per minute/hour/day) and HTML formatting.

- **Valid Parameters**: `Active`, `Profile`, `Target`, `Preview`, `Source`, `Email`, `Note`

### Printing

Send files to printers (physical or virtual) with personalized settings like color, tray selection, and copies.

- **Valid Parameters**: `Active`, `Profile`, `Target`, `Preview`, `Source`, `Printing`, `Note`

### FTP Upload

Automate file uploads to FTP servers.

- **Valid Parameters**: `Active`, `Profile`, `Target`, `Preview`, `Source`, `FTP`, `Note`

### Trigger Functions

Execute workflows based on custom-defined events or scheduled times.

- **Valid Parameters**: `Active`, `Profile`, `Target`, `Preview`, `Source`, `Trigger`, `Note`

 