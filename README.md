<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-gzip: Smaller files and messages. Cross-checked with zlib. The picture is of Frostbite, a white rattlesnake in the snow.">
</p>

<h1 align="center">rattle-framework-gzip</h1>

<p align="center">
  <b>gzip compression for <a href="https://github.com/anthropics/rattle">Rattle</a>, for files and for live messages.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-gzip/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-gzip/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#how-do-i-add-this-library-to-my-app">How do I add this library to my app?</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

This library makes data smaller, and restores it. It reads and writes the gzip format, which every browser understands. It can also compress a series of messages, where each message gets smaller because it is similar to the ones before it.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) is built from this library, and so is [rattle-framework-websocket](https://github.com/jtrefry/rattle-framework-websocket) for live messages. You can also use this library on its own.

## Why it is built this way

Text such as HTML and JSON often shrinks to a tenth of its size, so pages load faster and use less data.

Unpacking data from a stranger is risky. A file of a few kilobytes can unpack to gigabytes and use up all the memory of a server. With this library you always say how large the result may be, so that cannot happen.

## An example

This program compresses a page and unpacks it again. Then it compresses two similar messages.

```rust
#![dialect(Rust)]
#![never_panics]

use std::io::Write;

use gzip::{compress, decompress, Compression, Deflater, Error};

fn shrink() -> Result<String, Error> {
    // A whole file. Unpacking takes a limit, so a small input cannot fill the memory.
    let mut page = String::new();
    for number in 0..1000 {
        page.push_str(&format!("<li>Line {number} of the list</li>\n"));
    }
    let small = compress(page.as_bytes(), Compression::best());
    let back = decompress(&small, 1024 * 1024)?;

    // Messages on one connection. Each is packed with help from the ones before it.
    let mut stream = Deflater::new(Compression::fast());
    let first = stream.message(br#"{"player":"scout","x":12.5,"z":-3.25,"bites":0}"#);
    let second = stream.message(br#"{"player":"scout","x":12.6,"z":-3.25,"bites":0}"#);

    Ok(format!(
        "page {} -> {} bytes, same again: {}\nmessages 47 -> {} bytes, then 47 -> {} bytes\n",
        page.len(), small.len(), back == page.as_bytes(), first.len(), second.len(),
    ))
}

fn main() {
    let (Ok(text) | Err(text)) = shrink().map_err(|error| error.to_string());
    let _ = std::io::stdout().write_all(text.as_bytes());
}
```

It prints:

```text
page 29890 -> 2385 bytes, same again: true
messages 47 -> 52 bytes, then 47 -> 12 bytes
```

The second message takes only 12 bytes, because most of it was in the first one. CI builds this program on every change, and the compiler proves that it cannot panic.

## What is included

| Name | What it does |
|---|---|
| `compress(data, level)` | Creates a gzip file. The same input always gives the same result |
| `decompress(data, limit)` | Unpacks a gzip file, up to the size that you allow |
| `deflate(data, level)`, `inflate(data, limit)` | The same without the gzip header and checksum |
| `Deflater::new(level)`, then `message(data)` | Compresses a series of messages on one connection |
| `Compression::new(0..=9)`, `none`, `fast`, `best`, `default` | How hard to try. Higher levels are smaller but slower. The default is 6 |
| `crc32(data)`, `Crc32` | Calculates only the checksum |
| `Error` | Why unpacking failed: `Truncated`, `Invalid`, `TooLarge` or `Checksum` |

The names follow Rust's [`flate2`](https://docs.rs/flate2).

Use `Compression::best()` for files that you compress once, when you build or start your app. Use a low level for anything that you compress on every request.

## How small are the results?

About as small as those of zlib, the library that most software uses. These are the sizes at level 9, compared with zlib in Python 3.12:

| Input | Bytes | rattle-framework-gzip | zlib |
|---|---:|---:|---:|
| HTML list | 307,780 | 25,476 | 25,448 |
| JSON array | 823,505 | 62,425 | 62,395 |
| Program binary | 2,000,000 | 994,755 | 994,194 |
| Random bytes | 300,000 | 300,050 | 300,095 |
| Zeros | 1,000,000 | 985 | 985 |

You can repeat the comparison with `scripts/crosscheck.sh`.

## What it protects you from

- **Small files that unpack to a huge size.** Unpacking stops with `TooLarge` before it reaches your limit.
- **Damaged or altered files.** They are refused, and so is a file with extra data at the end.

**It cannot hide sizes.** Do not compress a secret together with text that a stranger can choose. The stranger could learn the secret by watching how the size changes.

## How it is tested

- Data of many kinds is compressed at all ten levels and unpacked again.
- Files made by zlib and Python are unpacked here, and files made here are unpacked by Python.
- Files are cut off at every byte and changed at every byte. None of them gives wrong data without an error.

## How do I add this library to my app?

You can add this library with the rattle-framework script, or you can clone it yourself. An app that you created with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) uses the script. An app that you set up by hand lists this library in Bazel.

### How do I add it with the script?

The script adds this library, and any other libraries that it needs. If you created your app with rattle-framework, run this command in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add gzip
```

### How do I add a clone by hand?

The Bazel module for this library is named `rattle_framework_gzip`. Put a clone of the library next to your app, at `../rattle-framework-gzip`. Then add this to `MODULE.bazel`, and add `@rattle_framework_gzip//:gzip` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_gzip")
local_path_override(
    module_name = "rattle_framework_gzip",
    path = "../rattle-framework-gzip",
)
```

### Where are the shared clone and registry instructions?

A hand-built app can clone this library, or it can get a listed library from the unofficial community registry. [Start an app](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md) has the shared instructions for both of those paths.

## Run the example yourself

You need x86-64 Linux, `git`, `curl`, and [Bazelisk](https://github.com/bazelbuild/bazelisk) installed as `bazel`. Put the compiler and the libraries next to each other in one folder:

```sh
mkdir rattle-dev && cd rattle-dev
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
git clone https://github.com/jtrefry/rattle-framework-gzip

# Download the compiler, so that you do not have to build it
mkdir -p rattle/rattle/build
curl -fsSL -o rattle/rattle/build/rattle https://github.com/jtrefry/rattle-framework-api/releases/download/rattle-3237c14/rattle
echo "f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle" | sha256sum -c
chmod +x rattle/rattle/build/rattle
```

Then run the program above:

```sh
cd rattle-framework-gzip
bazel run //:shrink
```

The first build takes 10 minutes or more, because it also checks the proofs of Rattle's own library. Later builds are much faster.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Its live updates are packed with this library, and shrink to about 3.5% of their size. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It also proves that `Compression::new` never gives a level above 9, and that the fixed code lengths are those of RFC 1951. For everything else, such as that unpacking gives back what was packed, we use tests to check that the library does the right thing. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` and `scripts/crosscheck.sh` on x86-64 Linux.

The snake at the top is Frostbite, one of the rare ones to be found in [Rattle Trail](https://github.com/jtrefry/rattle-trail).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
