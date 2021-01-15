There are two buttons for fixing corrupt documents:

"Fix Corrupt Documents": this button should only be displayed when you attempt to open a file and it fails to open in the SDK, which in general says there is some type of xml corruption in the file.  When the button is displayed, you can click it and it will attempt some known fixes and apply them to the file.

"Fix Document": this button is displayed for files that aren't necessarily corrupt from an xml tag structure perspective.  These are for files that have valid xml, but they are marked up in a way that in most cases, is not valid for the file format.  There are a few known scenarios that have been added to this feature and can be used to try correcting a file.  