## Quick start

```go
detector := langid.New(langid.NewConfig())
result, err := detector.Detect(text)
if err != nil {
    return err
}
if result.IsDecisive() {
    language, _ := result.Language()
    fmt.Println(language.Code(), language.Name(), language.Share())
    return nil
}
for _, row := range result.Languages() {
    fmt.Println(row.Code(), row.Share())
}
```

An English paragraph returns `en`, `English`, and `100`. An even English and French mix stays inconclusive: English `52`, French `48`. The decisive check uses basis points, then percent values are rounded. A 52 / 48 display can still fail the 15 point margin.

`Primary()` is the largest share even when the result is inconclusive. `ShareOf("fr")` is `0` when that language was dropped.
