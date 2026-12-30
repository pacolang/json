# JSON

Read and write JSON, for [Paco](https://github.com/pacolang/paco).

**Read this in:** **English** · [Português](README.pt-BR.md) · [Español](README.es.md)

An official library of the [Paco](https://github.com/pacolang/paco) ecosystem, kept out of `stdlib` by [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). It imports `stdlib` and nothing else.

## Installation

List it in your `paco.mod` and run `paco get`:

```toml
[dependencies]
"github.com/pacolang/json" = "v0.1.0-rc.1"
```

A version that ends in `-rc.N` is a release candidate. The final version comes when no bug is known in it.

## Usage

```paco
use github.com/pacolang/json;

fn main() {
    let text = "{\"name\": \"paco\", \"tags\": [1, 2.5]}";
    match json::parse(&text) {
        Ok(value) => {
            match value.get(&"name") {
                Some(name) => print(name.as_string().unwrap_or(&"no name")),
                None => print("no name"),
            }
            print(value.to_pretty());
        }
        Err(error) => print(error.display()), // 1:9: expected a value, found `x`
    }
}
```

## Rules

- `parse(&text)` gives a `Value`: `Null`, `Bool`, `Int(i64)`, `Float(f64)`, `String`, `Array` or `Object`. An `Error` has the line, the column and a message.
- A number with no fraction or exponent that fits in `i64` is an `Int`; any other is a `Float`. A number too large for `f64` is an error.
- The parser follows RFC 8259 and is strict: a repeated key, text after the value, a trailing comma, a comment and half of a surrogate pair are errors.
- An `Object` keeps the order of its keys. `==` ignores that order.
- Arrays and objects may be 128 levels deep.
- `to_string` writes one line and `to_pretty` indents by two spaces. Reading what they wrote gives the same value. A `Float` that is infinite or NaN is written as `null`, because JSON has no way to write it.

## Contributing

Run `paco test` before opening a pull request. A change to what the library accepts or writes starts as an issue in [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## License

Apache License, Version 2.0. See [`LICENSE`](LICENSE).
