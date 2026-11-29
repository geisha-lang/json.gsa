# json.gsa

Pure-Geisha RFC 8259 JSON parser and serializer, built on [`parsec`](https://github.com/geisha-lang/parsec.gsa) and `std.codec`.

## Installation

Add `json` to your `geisha.toml`:

```toml
[deps]
json = { git = "github.com/geisha-lang/json.gsa", version = "0.1.0" }
```

## Quick Example

```geisha
use std.result.{Result, Ok, Err}
use std.codec.{Encode, Decoder, object, (:=), (|>), succeed, req, str, int}
use json.{parse, stringify, stringifyPretty, toJson, decodeString}

def main(): Void = {
    let raw = "{\"name\":\"geisha\",\"ver\":2}";
    match parse(raw) {
        Ok(doc) -> printLn(stringifyPretty(doc)),
        Err(msg) -> printLn(msg),
    }
}
```

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 geisha fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha check
MACOSX_DEPLOYMENT_TARGET=14.0 geisha verify
MACOSX_DEPLOYMENT_TARGET=14.0 geisha doc json
MACOSX_DEPLOYMENT_TARGET=14.0 geisha test
```
