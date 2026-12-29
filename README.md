<p align="center"><img src=".github/header.svg" alt="blood-tiff: TIFF and BigTIFF pictures to RGBA" width="100%"></p>

# blood-tiff

[![CI](https://github.com/msalexms/blood-tiff/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-tiff/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-tiff?color=d3202f)](https://github.com/msalexms/blood-tiff/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**TIFF and BigTIFF pictures to RGBA, in plain Blood.**

Scanners, cameras, fax servers and scientific programs write very different files with the same `.tif` ending. This library reads the ones in common use and always gives the same thing: 8-bit RGBA, by rows, already turned the way it has to be seen. It follows the TIFF 6.0 specification and its supplements, and does no I/O: it takes bytes.

Since 0.0.26, Blood's own `image` package reads the simplest ones: the first page, in strips, of 8 or 16 bits, in grey, RGB or a palette, without compression or with PackBits, LZW or Deflate. This library is for the rest, below.

## Features

- **Compressions:** none, PackBits, LZW, Deflate, Zstandard, JPEG, and the fax ones: Modified Huffman, Group 3 (1D and 2D) and Group 4.
- **Depths:** whole numbers of 1 to 16, 24 and 32 bits, with or without sign, and fractions of 16, 32 and 64 bits.
- **Colours:** grey, RGB, palettes, YCbCr with shared colour, CMYK, CIELab and ICCLab, with either kind of alpha.
- **Layouts:** strips and tiles, mixed or separate planes, both byte orders, BigTIFF, files of many pages.
- Horizontal and floating-point predictors, inverted bit order, and all eight orientations.
- A limit of pixels before anything is decoded, and no crash with damaged files: they are part of its tests.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.1.3`](https://github.com/msalexms/blood-tiff/tree/v0.1.3); with Blood 0.0.19, [`v0.1.2`](https://github.com/msalexms/blood-tiff/tree/v0.1.2). Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep { name: "tiff", source: .Git { url: "https://github.com/msalexms/blood-tiff", tag: "v0.1.4" } }
]
```

Then run `blood pkg lock`.

## Quick start

```blood
/// The first page of a file, if it is a TIFF that is understood.
fn open_scan(path: str) -> Option<tiff.Picture> needs { std.sys.Fs } {
    let bytes = try { std.sys.Fs.read(path)? } catch { _ => return .None }
    if !tiff.is_tiff(bytes.view_of()) { return .None }
    try { .Some(tiff.decode(bytes.view_of(), tiff.Options {})?) } catch { _ => .None }
}
```

## Guide

### Pages

`count` says how many pictures a file has and `size` how large each one is, without decoding them. `Options { page: 2 }` asks for the third.

### Large pictures

`Options.max_pixels` is 64 million. A larger picture fails with `TooLarge { w, h }` before its memory is taken, so a small file can't ask for all of it.

### Fractions

Values from 0 to 1 are taken as they are. When there are others, as in heights or temperatures, the least one is black and the greatest is white.

### Damaged files

What is missing at the end of a strip is left at 0, and the rest of the picture is still given. Only a file without a usable structure fails with `Malformed`.

## API

| API | What it does |
| --- | --- |
| `is_tiff(bytes)` | Whether they start as a TIFF does |
| `count(bytes)` | How many pictures there are |
| `size(bytes, page)` | The width and height of one, as it will be given |
| `decode(bytes, options)` | A `Picture`: `w`, `h` and `pixels` |
| `Options` | `page` and `max_pixels` |
| `Error` | `Malformed`, `Unsupported { what }` or `TooLarge { w, h }` |

## Platforms

Linux and Windows; it is plain Blood. CI tests it on Linux.

## Limits

- It doesn't write TIFF files.
- Colour profiles (ICC) are ignored: RGB is taken as sRGB, and CMYK is converted with the plain formula.
- The first kind of JPEG (compression 6) is read only when it is a whole JPEG stream, not in pieces.
- Not read: JPEG of 12 bits or with four samples, LogLuv, camera raw mosaics, JPEG 2000, WebP and LZMA.

## Development

```sh
blood test
```

The pictures in `fixtures` were written by libtiff, tifffile and by hand, and each one is compared with the points it was made from.

## Related

- [blood-ico](https://github.com/msalexms/blood-ico): the same for icons and cursors.
- [blood-mdblocks](https://github.com/msalexms/blood-mdblocks): Markdown to draw, whose pictures may be of this kind.

## Licence

MIT, see [LICENSE](LICENSE).
