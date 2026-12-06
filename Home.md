## go-langid

`go.rumenx.com/langid` identifies the language of a text. A clear document returns one language code. A close split returns each language with its share.

Repository: [RumenDamyanov/go-langid](https://github.com/RumenDamyanov/go-langid)

The same profiles and thresholds are implemented in [php-langid](https://github.com/RumenDamyanov/php-langid) and [rust-langid](https://github.com/RumenDamyanov/rust-langid).

### Start here

- [Installation](Installation)
- [Quick start](Quick-Start)
- [Configuration](Configuration)
- [Files](Files)
- [Examples](Examples)
- [Development](Development)

### How this module differs

- Configuration methods return a new `Config` and an error when the value is out of range.
- `DetectDirectory` takes the recursive flag because Go has no default arguments. `true` walks subdirectories.
- `Outcome().Decisive()` is true when the result is one language code.
