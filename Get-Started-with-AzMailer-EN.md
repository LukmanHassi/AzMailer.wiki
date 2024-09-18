
# Get Started with AzMailer

## Requirements

- **AzMailer**: [Download AzMailer](https://download.obynt.com/azmailer/azmailer.zip)
- **.NET Runtime**: [Download .NET Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-8.0.8-windows-x64-installer) (installed by default on Windows 11)
- **WebView Runtime**: [Download WebView Runtime](https://msedge.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/05e60450-4888-45df-a717-74150a661bcd/Microsoft.WebView2.FixedVersionRuntime.128.0.2739.79.x64.cab) (installed by default on Windows 11)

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

## Workflow

Workflows automate the sequence of actions when files are moved to the pool.
```Parameters
 "Active", "Profile", "Target", "SearchPattern", "Flow",  "User", "Pass", "Pool", "Note"
```
- **Parameter details**:

  - `Active`: Check this box to enable the workflow. If unchecked, the workflow will be inactive.
  - `Profile`: Assign a unique name to the workflow.
  - `Target`: Assign profiles for different users if multiple people share the database.
  - `SearchPattern`: Define the file types to process (e.g., `*.*` for all files, `*.pdf` for PDFs only, `any?name.csv` for specific filenames).
  - `Flow`: Define the order and number of actions.
  - `User`: Required if the pool folder is access-protected.
  - `Pass`: Required if the pool folder is access-protected.
  - `Pool`: Select the folder where files will be processed. Files from this folder will enter the workflow.
  - `Note`: Add a description (optional, no functional impact).

Example, to print a file:
```json
[{
  "Print": {}
}]
```

