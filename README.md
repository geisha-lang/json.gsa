# json.sdr

Pure-Sidra RFC 8259 JSON parser and serializer, built on [`parsec`](https://github.com/sidra-lang/parsec.sdr) and `std.codec`.

## Installation

Add `json` to your `sidra.toml`:

```toml
[deps]
json = { git = "github.com/sidra-lang/json.sdr", version = "0.1.0" }
```

## Quick Example

```sidra
use std.result.{Result, Ok, Err}
use std.codec.{Encode, Decoder, object, (:=), (|>), succeed, req, str, int}
use json.{parse, stringify, stringifyPretty, toJson, decodeString}

def main(): Void = {
    let raw = "{\"name\":\"sidra\",\"ver\":2}";
    match parse(raw) {
        Ok(doc) -> printLn(stringifyPretty(doc)),
        Err(msg) -> printLn(msg),
    }
}
```

## Verification

```sh
MACOSX_DEPLOYMENT_TARGET=14.0 sidra fmt --check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra check
MACOSX_DEPLOYMENT_TARGET=14.0 sidra verify
MACOSX_DEPLOYMENT_TARGET=14.0 sidra doc json
MACOSX_DEPLOYMENT_TARGET=14.0 sidra test
```
