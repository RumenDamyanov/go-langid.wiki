## Development

```bash
make quality
make test-coverage
make wiki
```

`make quality` runs `go vet` and `go test ./...`.

`testdata/samples.json` is the shared fixture. The Go, PHP, and Rust packages must report the same basis points and the same decisive flags for those paragraphs. Mixed samples are built the same way: the French quotation is appended to the English paragraph, the half sample joins English and French, and the four-language sample joins English, French, German, and Swedish.

Profiles live in `data/profiles.txt` and `data/casefold.tsv`. They are embedded with `//go:embed`. Regenerate them from the packages workspace with `langid/tools/build_profiles.py`, then copy the files into this module, `php-langid`, and `rust-langid`.

Publish the wiki after the GitHub wiki exists:

```bash
wiki/scripts/update-wiki.sh --push
```
