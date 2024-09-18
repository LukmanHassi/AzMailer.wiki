### Create Modern Wiki
### Create Professional Documentation like a Big Software Company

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

## Workflow 

Workflows automate the sequence of actions when files are moved to the pool.
- **Parameters**: `Active`, `Profile`, `Target`, `SearchPattern`, `Flow`, `User`, `Pass`, `Pool`, `Note`
- **Parameter Details**:

  - `Active`: Check this box to enable the workflow. If unchecked, the workflow will be inactive.
  - `Profile`: Assign a unique name to the workflow.
  - `Target`: Assign profiles for different users if multiple people share the database.
  - `SearchPattern`: Define the file types to process (e.g., `*.*` for all files, `*.pdf` for PDFs only, `any?name.csv` for specific filenames).
  - `Flow`: Define the actions, order, and number.
  - `User`: Required if the pool folder is access-protected.
  - `Pass`: Required if the pool folder is access-protected.
  - `Pool`: Select the folder where files will be processed. Files from this folder will enter the workflow.
  - `Note`: Add a description (optional, no functional impact).

Example, to print a file:
```json
[
  {"Print": {}}
]
```

## Actions

### Name

Rename files based on predefined rules using either fixed names or variables.

Parameters:
```json
{"Name":{"Active":"","Profile":"","Target":"","Preview":"","Source":"","NewName":"","Note":""}}
```

- **Parameter Details**:
  - `Active`: Workflow status
    - 0: Active
    - 1: Inactive
  - `Profile`: Assign a unique name to the workflow.
  - `Target`: Assign profiles for different users if multiple people share the database.
  - `Preview`: Window status
    - 0: The window will not open, and the data will be processed in the background.
    - 1: A window will open, and it will wait for user interaction.
  - `Source`: Full path of the file to be processed.
  - `NewName`: Enter the new name to specify how the files should be renamed. The `+` operator is used for string concatenation.
  - Variables:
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
  - `Note`: Add a description (optional, no functional impact).

Examples:
- Static name:
  ```text
  Invoice.pdf
  ```
- Dynamic name:
  ```text
  %HH%-%mm%-%filename%.pdf
  ```

### Merge

Merge PDFs, insert images, and add text.

Parameters:
```json
{"Merge":{"Active":"","Profile":"","Target":"","Preview":"","Source":"","Stamp":"","Pages":"","PositionXY":"","ScaleXY":"","Font":"","Note":""}}
```
- **Parameter Details**:
  - `Active`: Workflow status
    - 0: Active
    - 1: Inactive
  - `Profile`: Assign a unique name to the workflow.
  - `Target`: Assign profiles for different users if multiple people share the database.
  - `Preview`: Window status
    - 0: The window will not open, and the data will be processed in the background.
    - 1: A window will open, and it will wait for user interaction.
  - `Source`: Full path of the file to be processed.
  - `Stamp`: Apply a PDF, image, or text as a stamp.
  - `Pages`: Define the pages on which changes apply (e.g., all pages `~`, or specific pages `2,4`).
  - `PositionXY`: Specify the horizontal (X) and vertical (Y) positions of the text or image on the page.
  - `ScaleXY`: Scale the object horizontally (width) and vertically (height).
  - `Font`: Set the font color and size. For example, `252, 0, 0, 12` (RGB and size).
  - `Note`: Add a description (optional, no functional impact).

Examples:
- Add PNG signature:
  ```text
  Invoice.pdf
  ```

### XBuy

Create and validate XInvoices according to current standards.

Parameters:
```json
{"XBuy":{"Active":"","Profile":"","Target":"","Preview":"","Source":"","Recept":"","Note":""}}
```
- **Parameter Details**:
  - `Active`: Workflow status
    - 0: Active
    - 1: Inactive
  - `Profile`: Assign a unique name to the workflow.
  - `Target`: Assign profiles for different users if multiple people share the database.
  - `Preview`: Window status
    - 0: The window will not open, and the data will be processed in the background.
    - 1: A window will open, and it will wait for user interaction.
  - `Source`: Full path of the file to be processed.
  - `Note`: Add a description (optional, no functional impact).

### Copy

Automate file copying to local directories or network locations.

Parameters:
```json
{"Copy":{"Active":"","Profile":"","Target":"","Preview":"","Source":"","Pattern":"","Overwrite":"","User":"","Pass":"","Destination":"","Note":""}}
```
- **Parameter Details**:
  - `Active`: Workflow status
    - 0: Active
    - 1: Inactive
  - `Profile`: Assign a unique name to the workflow.
  - `Target`: Assign profiles for different users if multiple people share the database.
  - `Preview`: Window status
    - 0: The window will not open, and the data will be processed in the background.
    - 1: A window will open, and it will wait for user interaction.
  - `Source`: Full path of the file to be processed.
  - `Pattern`: Specify how the folder should be named before the file is copied. The `+` operator is used for string concatenation.
  - Variables:
    - `%yyyy%`: Year
    - `%MM%`: Month
    - `%dd%`: Day
    - `%HH%`: Hour
    - `%mm%`: Minute
    - `%ss%`: Second
    - `%fff%`: Millisecond
  - `Overwrite`: If a file is found in the target folder.
    - 0: Skip
    - 1: Overwrite
  - `User`: Required if the file to be copied is access-protected.
  - `Pass`: Required if the file to be copied is access-protected.
  - `Destination`: Folder path where the file must be copied.
  - `Note`: Add a description (optional, no functional impact).

### Mail

Send files via SMTP with customizable email limits (e.g., emails per minute/hour/day) and HTML formatting.

Parameters:
```json
{"Mail":{"Active":"","Profile":"","Target":"","Preview":"","Source":"","SendLimitD":"","SendLimitH":"","SendLimitM":"","SendMethod":"","List":"","FromMail":"","FromName":"","ToMail":"","CcMail":"","BccMail":"","Signature":"","Subject":"","Attachment":"","SMTPServer":"","SMTPPort":"","SMTPUser":"","SMTPPassword":"","SaveInSent":"","IMAPServer":"","IMAPPort":"","IMAPUser":"","IMAPPassword":"","Note":""}}
```
- **Parameter Details**:
  - `Active`: Workflow status
    - 0: Active
    - 1: Inactive
  - `Profile`: Assign a unique name to the workflow.
  - `Target`: Assign profiles for different users if multiple people share the database.
  - `Preview`: Window status
    - 0: The window will not open, and the data

 will be processed in the background.
    - 1: A window will open, and it will wait for user interaction.
  - `Source`: Full path of the file to be processed.
  - `SendLimitD`: Number of emails allowed to send daily.
  - `SendLimitH`: Number of emails allowed to send hourly.
  - `SendLimitM`: Number of emails allowed to send per minute.
  - `SendMethod`: Defines the recipient structure:
    - 0: Enter a single email address.
    - 1: Use the `List` parameter to provide an address book in CSV format.
  - `List`: Full path of the file to be processed. If the `SendMethod` is set to 1, the recipient address must be specified.
  - `FromMail`: Sender email address.
  - `FromName`: Sender name.
  - `ToMail`: Recipient email address.
  - `CcMail`: CC recipient email address.
  - `BccMail`: BCC recipient email address.
  - `Signature`: Sender signature.
  - `Subject`: Email subject.
  - `Attachment`: File attachment.
  - `SMTPServer`: SMTP server name.
  - `SMTPPort`: SMTP server port number.
  - `SMTPUser`: Username for the SMTP server.
  - `SMTPPassword`: Password for the SMTP server.
  - `SaveInSent`: Save the email in the "Sent" folder.
    - 0: Don't save.
    - 1: Save.
  - `IMAPServer`: IMAP server name.
  - `IMAPPort`: IMAP server port number.
  - `IMAPUser`: Username for the IMAP server.
  - `IMAPPassword`: Password for the IMAP server.
  - `Note`: Add a description (optional, no functional impact).

Examples:
- Static email:
  ```text
  info@obynt.com
  ```
- Dynamic email:
  ```text
  %name%@%domain%.com
  ```

### Print

Automate printing PDF files. Each printer name (queue) requires a configuration file at `%userprofile%\AppData\Local\azmailer\pool\AzMailer`.

Parameters:
```json
{"Print":{"Active":"","Profile":"","Target":"","Preview":"","Source":"","Queue":"","Pages":"","DPI":"","Duplex":"","Note":""}}
```
- **Parameter Details**:
  - `Active`: Workflow status
    - 0: Active
    - 1: Inactive
  - `Profile`: Assign a unique name to the workflow.
  - `Target`: Assign profiles for different users if multiple people share the database.
  - `Preview`: Window status
    - 0: The window will not open, and the data will be processed in the background.
    - 1: A window will open, and it will wait for user interaction.
  - `Source`: Full path of the file to be processed.
  - `Queue`: Name of the printer to use.
  - `Pages`: Define the pages to be printed (e.g., all pages `~`, or specific pages `2,4`).
  - `DPI`: Dots per inch for printing resolution.
  - `Duplex`: Duplex printing option.
  - `Note`: Add a description (optional, no functional impact).

Examples:
- Print all pages:
  ```text
  ~
  ```
- Print specific pages:
  ```text
  1,3,5
  ```

---

This guide is intended to help you get started with AzMailer and configure various workflows and automation tasks. For further assistance, refer to the in-built help documentation or contact AzMailer support.