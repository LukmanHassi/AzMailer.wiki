### Renaming Files

rename files based on predefined rules using either fixed names or variables.

Parameters:
```text
"Name":{"Active":"","Profile":"","Target":"","Preview":"","Source":"","NewName":"","Note":""}
```

- **Parameters details**:
- `Active`: Check this box to enable the workflow. If unchecked, the workflow will be inactive.
- `Profile`:   Assign a unique name to the workflow.
- `Target`: Assign profiles for different users if multiple people share the database.
- `Preview`: When the preview is set to 0, the action window will not open, and the data will be processed in the background. antherweis, if the preview is set to 1, a window will open, and it will wait for user interaction." 

 - `Source`: Source is the full path of the file to be processed
- `NewName`: Enter the new name here to specify how the files should be renamed
Available variables for NewName:
- %yyyy%: Year
- %MM%: Month
- %dd%: Day
- %HH%: Hour
- %mm%: Minute
- %ss%: Second
- %fff%: Millisecond
- %filename%: Original filename
- %extension%: File extension
- %filenamewithoutextension%: Filename without extension
- `Note`: Add a description (optional, no functional impact).

Examples:
Static name :
```text
Invoice.pdf
```

Dynamic name :
```text
%HH%-%mm%-%filename%.pdf
