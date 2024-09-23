# Know-How Guide: Automating File Renaming with AzMailer

AzMailer is a tool designed for automating repetitive document-related tasks. One of its features is the **Rename Action**, which allows you to rename files automatically based on predefined rules or variables. This guide focuses on how to effectively use the Rename Action in AzMailer to streamline your document renaming workflows.

## What is the Rename Action?

The **Rename Action** in AzMailer automates the process of renaming files based on specific patterns or variables. Whether you're renaming files to reflect the current timestamp, original filename, or other metadata, this action ensures consistency and reduces manual work.

### Key Features:
- Automates renaming of files using fixed names or dynamic variables (e.g., timestamps).
- Can be triggered automatically or manually, allowing flexibility based on your workflow needs.
- Supports both background execution and user-interactive modes for previewing results.

## Parameters Overview

Here are the key parameters involved in configuring a **Rename Action**:

{"Name":{"Active":"","Profile":"","Target":"","Preview":"","Source":"","NewName":"","Note":""}}

### Parameter Details:
- **Active**: Specifies if the action is active. Use `1` for active and `0` for inactive.
- **Profile**: Unique identifier for the action profile, especially useful if multiple profiles are used across different users. 
- **Target**: Assign profiles to specific users when multiple people share the database, or set the profile to 'default'. Only one profile can be set as the default.
- **Preview**: Set '0' to process data in the background with no window displayed. Set '1' if user interaction is required, a window will open.
- **Source**: Full path of the file to be renamed.
- **NewName**: The new name pattern for the file. You can use both static text and variables (detailed below).
  - `%yyyy%`: Year (e.g., 2024)
  - `%MM%`: Month (e.g., 09)
  - `%dd%`: Day (e.g., 23)
  - `%HH%`: Hour (e.g., 14)
  - `%mm%`: Minute (e.g., 45)
  - `%ss%`: Second (e.g., 08)
  - `%fff%`: Millisecond (e.g., 123)
  - `%filename%`: Original filename (e.g., `Document1`)
  - `%extension%`: Original file extension (e.g., `.pdf`)
  - `%filenamewithoutextension%`: Filename without the extension (e.g., `Document1`)
- **Note**: Optional description of the action, used for reference purposes but has no functional impact.

## Variables Available for Renaming

When renaming files, you can utilize several dynamic variables to create custom file names. Below are the supported variables:


## Example: Rename File with Timestamp and Original Filename

The following example demonstrates how to rename a file by combining the current hour, minute, and the original filename:

```json
[
  {"Name": {"NewName":"%HH% + %mm% + - + %filename%"}}
]
```

In this example:
- **%HH%**: Current hour.
- **%mm%**: Current minute.
- **%filename%**: Original filename.

So if the file's original name is `Report.pdf` and the action runs at 14:45, the renamed file will be something like `1445 - Report.pdf`.

## Manual vs. Automatic Execution

### Automatic Execution:
The Rename Action can be triggered automatically when a file is placed in a user-defined folder (called a **pool**). This is perfect for hands-free operation, ensuring that your files are renamed consistently without manual input.

### Manual Execution:
For greater control, you can also trigger the Rename Action manually via the AzMailer GUI. This is especially useful when you want to preview the results or apply the renaming process only to selected files.


## Conclusion

By incorporating the Rename Action into your workflow, you can save time and effort by automating the file renaming process. Whether for organizing documents by timestamps, applying consistent naming conventions, or managing large batches of files, AzMailer’s Rename Action offers the flexibility and power needed to streamline these tasks efficiently.