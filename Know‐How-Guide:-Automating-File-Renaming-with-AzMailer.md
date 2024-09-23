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

```json
{
  "Name": {
    "Active": "",
    "Profile": "",
    "Target": "",
    "Preview": "",
    "Source": "",
    "NewName": "",
    "Note": ""
  }
}
```

### Parameter Details:
- **Active**: Specifies if the action is active. Use `1` for active and `0` for inactive.
- **Profile**: Unique identifier for the action profile, especially useful if multiple profiles are used across different users. For a shared environment, you can set a profile as `default`.
- **Target**: Allows assigning specific profiles to users. If not specified, the action applies the `default` profile.
- **Preview**: Set to `0` to run the action in the background with no interaction. Set to `1` if you need to preview the renaming process via a pop-up window.
- **Source**: Full path of the file to be renamed.
- **NewName**: The new name pattern for the file. You can use both static text and variables (detailed below).
- **Note**: Optional description of the action, used for reference purposes but has no functional impact.

## Variables Available for Renaming

When renaming files, you can utilize several dynamic variables to create custom file names. Below are the supported variables:

- **%yyyy%**: Year (e.g., 2024)
- **%MM%**: Month (e.g., 09)
- **%dd%**: Day (e.g., 23)
- **%HH%**: Hour (e.g., 14)
- **%mm%**: Minute (e.g., 45)
- **%ss%**: Second (e.g., 08)
- **%fff%**: Millisecond (e.g., 123)
- **%filename%**: Original filename (e.g., `Document1`)
- **%extension%**: Original file extension (e.g., `.pdf`)
- **%filenamewithoutextension%**: Filename without the extension (e.g., `Document1`)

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

So if the file's original name is `Report.pdf` and the action runs at 14:45, the renamed file will be something like `14 + 45 + - + Report.pdf`.

## Manual vs. Automatic Execution

### Automatic Execution:
The Rename Action can be triggered automatically when a file is placed in a user-defined folder (called a **pool**). This is perfect for hands-free operation, ensuring that your files are renamed consistently without manual input.

### Manual Execution:
For greater control, you can also trigger the Rename Action manually via the AzMailer GUI. This is especially useful when you want to preview the results or apply the renaming process only to selected files.

## Best Practices for Using Rename Actions

- **Use Descriptive Profiles**: If multiple users share the system, assign meaningful profile names so actions can be easily identified.
- **Test in Preview Mode**: Before committing changes, use the **Preview** parameter set to `1` to visualize the renaming process, ensuring it works as expected.
- **Leverage Variables**: Take full advantage of dynamic variables to create highly customized file names, combining timestamps, original filenames, and even user-specific data.

## Conclusion

By incorporating the Rename Action into your workflow, you can save time and effort by automating the file renaming process. Whether for organizing documents by timestamps, applying consistent naming conventions, or managing large batches of files, AzMailer’s Rename Action offers the flexibility and power needed to streamline these tasks efficiently.