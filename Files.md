## Files

```go
result, err := detector.DetectFile("notes/sofia.txt")
batch, err := detector.DetectDirectory("/documents", true)
paths := detector.DetectPaths([]string{"a.txt", "missing.txt"})
```

`DetectFile` returns the error. `DetectPaths` records one error per path and continues. `DetectDirectory` returns an error for a missing directory, a file path, an empty path, or a listing over `MaxFiles`. Files inside the directory that cannot be scored are recorded on the batch.

Text extensions are `txt`, `md`, `markdown`, `html`, `htm`, `xhtml`, `xml`, `csv`, `json`, `rst`, `log`, and `text`. HTML and XML lose tags, comments, scripts, and styles. Named entities `amp`, `lt`, `gt`, `quot`, `apos`, and `nbsp` are decoded, as are numeric character references. UTF-8 and UTF-16 with a BOM are accepted. A truncated UTF-16 file is `invalid_encoding`.

`pdf`, `doc`, `docx`, `rtf`, `odt`, `ppt`, `pptx`, `xls`, and `xlsx` are `binary_document`. A string that starts with `%PDF` or contains a NUL byte is the same error. Other extensions, dotfiles, and symbolic links are omitted. `DetectDirectory(path, false)` stays in that directory.

| Reason | When |
| --- | --- |
| `text_too_short` | Fewer letters than `MinLetters` |
| `no_classifiable_text` | No selected language could be scored |
| `invalid_encoding` | Not UTF-8 or a supported UTF-16 BOM |
| `binary_document` | PDF, Office, `%PDF`, or a NUL byte |
| `file_not_found` | The path does not exist |
| `file_too_large` | Larger than `MaxBytes` |
| `unreadable` | The path exists but cannot be read |
| `not_a_directory` | A directory was required |
| `not_a_file` | A file was required |
| `invalid_path` | Empty path or a NUL byte |
| `invalid_config` | A setting is outside its range |
| `unknown_language` | `WithOnlyLanguages` named a missing code |
| `too_many_files` | The listing is larger than `MaxFiles` |
