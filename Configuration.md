## Configuration

```go
config, err := langid.NewConfig().
    WithMinShare(5500).
    WithMinMargin(1500).
    WithNoiseFloor(200).
    WithMaxLanguages(0).
    WithIndexMode(langid.ByLanguage).
    WithShareScale(langid.Percent).
    WithOnlyLanguages([]string{"en", "bg", "fr"})
```

| Setting | Default | Meaning |
| --- | --- | --- |
| `WithMinShare` | `5500` | Top language must reach 55% |
| `WithMinMargin` | `1500` | Lead over the second language, in basis points |
| `WithNoiseFloor` | `200` | Drop languages under 2%, then rescale |
| `WithMaxLanguages` | `0` | No cap. A positive cap does not change `IsDecisive` |
| `WithChunkChars` | `280` | Target letters in a chunk. At least 20 |
| `WithMinChunkLetters` | `50` | Smaller trailing chunks merge backward |
| `WithMinLetters` | `40` | Shorter text is `text_too_short` |
| `WithMaxBytes` | `5242880` | File size limit |
| `WithMaxFiles` | `5000` | Directory listing limit |

Shares, margins, and the noise floor must be between 0 and 10000. `WithOnlyLanguages` rejects an empty list and an empty code. An unknown code fails later, when the text is scored, with `unknown_language`.

`ByLanguage` pairs the code with the share. `ByShare` pairs the share with the code. `ByOrder` keeps the English name. `BasisPoints` sums to 10000. `Percent` sums to 100.
