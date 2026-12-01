# bidama-toriyose

toriyose (取り寄せ): fetching on order — what a frontend asks for and keeps. Its levels: `danpen` (断片, a fragment), `kyasshu` (キャッシュ, cache), `outou` (応答, a response)

toriyose (取り寄せ): a blue bidama: fetching on order — what a frontend asks for and keeps. Its levels

## Use

In a project's Bluefile:

```
source("bidama-toriyose", "github:pleme-io/bidama-toriyose", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("toriyose", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/toriyose/toriyose.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/toriyose` with its history.
