## Description
EssentialHelpMVC library facilitates the way to recognize the type of a document.

***
## MimeType
### GetMimeType
Get the MimeType of a file converted to an array of bytes.

###### This tool supports BMP, DOC, EXE_DLL, GIF, ICO, JPG, MP3, OGG, PDF, PNG, RAR, SWF, TIFF, TORRENT, TTF, WAV_AVI, WMV_WMA, ZIP_DOCX formats.

```
var arrayBytes = File.ReadAllBytes(fileName);
var mimeType = MimeType.GetMimeType(arrayBytes);

/// output result: image/jpeg
```