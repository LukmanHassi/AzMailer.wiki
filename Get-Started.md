# Get Started with AzMailer

## Requirements

- **AzMailer**: [Download AzMailer](https://download.obynt.com/azmailer/azmailer.zip)
- **.NET Runtime**: [Download .NET Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-8.0.8-windows-x64-installer)
- **WebView Runtime**: [Download WebView Runtime](https://msedge.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/05e60450-4888-45df-a717-74150a661bcd/Microsoft.WebView2.FixedVersionRuntime.128.0.2739.79.x64.cab)

## Installation Steps

1. Install the **.NET Runtime** and **WebView Runtime**.
2. Extract the downloaded AzMailer zip file.
3. Create a shortcut to `azmailer.exe` on your desktop.
4. Upon first launch, the software will automatically create a database and default settings in `%userprofile%\AppData\Local\azmailer\DB`.
5. A workflow pool folder will be created at `%userprofile%\AppData\Local\azmailer\pool\AzMailer`.
6. A PDF printer named "AzMailer" will be set up, and the output will be saved to `%userprofile%\AppData\Local\azmailer\pool\AzMailer`.

## Multi-User Setup

To enable multiple users to work with the same database across different computers:

1. Move the database to a shared folder.
2. Edit the `path.json` file located in the installation directory under `AzMailer\Environment\path.json`.
3. Update the path in the JSON file to the new shared database location.

## Workflow Configuration

Workflows in AzMailer define the sequence of actions when a file is added to the pool.

### Steps to Create a Workflow:

1. Open the **Workflow Profile Wizard**.
2. **Name**: Give the workflow a unique name.
3. **Pool**: Select the folder where files will be processed. Files from this folder are pulled into the workflow.
4. **Username and Password**: Required if the pool folder has restricted permissions.
5. **Search Pattern**: Define the file types the workflow will process (e.g., `*.*` for all files, `*.pdf` for only PDF files, `any?name.csv` for files ending with "name.csv").
6. **Target**: Set specific profiles for individual users if multiple people are sharing the database.
7. **Note**: Add an optional description (no functional impact).
8. **Active**: Enable the workflow by checking this box. If unchecked, the workflow will be ignored.

### Workflow Commands

Commands in AzMailer are written in JSON format. For example, to print a file, the command would look like:

```json
[{
  "Print": {}
}]
```

This command will print the file using the default printer profile. You can embed the command directly in the file (PDF or text):

```json
[{
  "Print": {}
}]
```

To run multiple commands, separate them with a comma:

```json
[{
  "Copy": {},
  "Print": {}
}]
```

### Renaming Files Automatically

You can rename files using predefined rules for consistency. Use either a constant name or variables for dynamic naming:

Example of a static name:

```text
Invoice.pdf
```

Example of a dynamic name:

```text
%HH%-%mm%-%filename%.pdf
```

This will result in an output like: `1010-30-originalname.pdf`.

List of available variables:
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

### Additional Settings

- **Source**: The full path of the file to be renamed.
- **Profile**: The profile name. Use this to target specific workflows.
- **Target**: This can be either a username or 'default'.
- **Note**: Optional description (no functional impact).
- **Active**: Check to activate the workflow.
- **Preview**: If set to 1, a window will open for user interaction; otherwise, the task will run silently in the background.

## PDF Editing and Additional Features

AzMailer also provides the following functionalities:

- **PDF Editing**: Merge multiple PDFs, insert images, and add text.
- **XRechnung**: Create and validate XRechnungen following current standards.
- **File Copying**: Automate file copying to local directories or network locations.
- **Email Sending**: Send files via SMTP with HTML formatting and customizable sending limits (e.g., emails per minute/hour/day).
- **Printing**: Send files to physical or virtual printers with personalized settings (color, paper tray, number of copies, etc.).
- **FTP Upload**: Upload files to FTP servers automatically.
- **Trigger Functions**: Execute workflows based on time schedules or custom-defined events.

This provides a modern, streamlined approach to configuring and automating your workflows with AzMailer.