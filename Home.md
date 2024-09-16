


# Get Started Wiki

## Requirements

- **AzMailer**: [Download AzMailer](https://download.obynt.com/azmailer/azmailer.zip)
- **.NET Runtime**: [Download .NET Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-8.0.8-windows-x64-installer)
- **WebView Runtime**: [Download WebView Runtime](https://msedge.sf.dl.delivery.mp.microsoft.com/filestreamingservice/files/05e60450-4888-45df-a717-74150a661bcd/Microsoft.WebView2.FixedVersionRuntime.128.0.2739.79.x64.cab)

## Installation Steps

1. Install **.NET Runtime** and **WebView Runtime**.
2. Extract the downloaded AzMailer zip file.
3. Create a shortcut to `azmailer.exe` on your desktop.
4. On first launch, the software will automatically create a database and default settings in `%userprofile%\AppData\Local\azmailer\DB`.
5. A workflow pool folder will also be created at `%userprofile%\AppData\Local\azmailer\pool\AzMailer`.
6. A PDF printer named "AzMailer" will be set up, and the output will be saved to `%userprofile%\AppData\Local\azmailer\pool\AzMailer`.

## Multi-User Setup

To allow multiple users from different computers to work with the same database, follow these steps:

1. Migrate the database to a shared folder.
2. Modify the reference to the database location in `path.json`, which is located in the installation directory under `AzMailer\Environment\path.json`.
3. Update the path in the JSON file to point to the new shared database location.

## Workflow Configuration

Workflows in AzMailer define the sequence of actions when a file is added to the pool.

To create a workflow:

1. Open the **Workflow Profile Wizard**.
2. **Name**: Assign a name to the workflow.
3. **Pool**: Select the folder where all files will be processed. Files are pulled from this directory for workflow actions.
4. **Username and Password**: Required if the pool folder has restricted permissions.
5. **Search Pattern**: Specify the file types the workflow should process (e.g., `*.*` for all files, `*.pdf` for only PDF files, `any?name.csv` for files ending with "name.csv").
6. **Target**: By default, this applies to all users. You can create specific profiles for individual users if multiple people share the same database.
7. **Note**: Optional text for documentation purposes—this has no impact on functionality.
8. **Active**: Check this option to enable the workflow. If unchecked, the workflow will be ignored.

### Workflow Commands

Commands are written in JSON format. For example, to print a file, the command in AzMailer would look like this:

```json
[{
  "Print": {}
}]
```

This will search the default profile in the printer list and send the file to print. To trigger this command from an incoming file (such as in a PDF or text file), embed the following in the file:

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

--- 

