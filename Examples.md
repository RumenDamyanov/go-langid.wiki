## Examples

On this page:

- [One language](#one-language)
- [A close split](#a-close-split)
- [A quotation](#a-quotation)
- [Basis points](#basis-points)
- [An allow-list](#an-allow-list)
- [A directory](#a-directory)

---

### One language

```go
result, err := langid.New(langid.NewConfig()).Detect(englishParagraph)
language, ok := result.Language()
// ok, code en, name English, share 100
```

> A consistent English paragraph is decisive. The share is 100 percent.

### A close split

```go
result, err := langid.New(langid.NewConfig()).Detect(english + "\n" + french)
result.IsDecisive()          // false
result.ShareOf("en")         // 52
result.ShareOf("fr")         // 48
result.Indexed().ByLanguage  // en 52, fr 48
```

> The lead is about two points. The default margin is 15, so the result stays a distribution.

### A quotation

```go
result, err := langid.New(langid.NewConfig()).Detect(english + " " + frenchSentence)
result.IsDecisive()  // true
result.ShareOf("en") // 75
result.ShareOf("fr") // 25
```

> A short French sentence inside an English document does not change the language.

### Basis points

```go
config := langid.NewConfig().WithShareScale(langid.BasisPoints)
result, err := langid.New(config).Detect(english + "\n" + french)
// en 5159, fr 4841, not decisive
```

> The decisive check always uses basis points. Percent output is a later rounding of the same scores.

### An allow-list

```go
config, err := langid.NewConfig().WithOnlyLanguages([]string{"en", "fr"})
result, err := langid.New(config).Detect(frenchParagraph)
```

> Codes are lowercased. A repeated code is kept once. `zz` returns `unknown_language`.

### A directory

```go
batch, err := detector.DetectDirectory("/documents", true)
for _, file := range batch.Files() {
    if !file.OK() {
        fmt.Println(file.Path(), file.Err().(*langid.Error).Reason)
        continue
    }
    fmt.Println(file.Path(), file.Detection().Primary().Code())
}
```

> One PDF does not discard the text files. The PDF is `binary_document`.
