# libavif

**AVIF for sysl.** AVIF is a still image compressed by AV1, a video codec, inside a HEIF container.
It is smaller than JPEG and WebP at the same quality, it carries an alpha channel, and it takes far
longer to write than either.

*An independent sysl package for libavif. It is not affiliated with or endorsed by libavif's authors or trademark holders.*

```
dependencies {
  libavif { git = "github.com/sysl-lang/libavif", version = "0.1.0" }
}
```

`sh.sysl.libwebp` is the package for WebP, and `sh.sysl.stb` the one for PNG and JPEG.

## The three calls

```sysl
import sh.sysl.libavif.*

val info = probe(bytes)?                       // the dimensions and the rest of the header
val img  = decode_rgba(bytes)?                 // &Image; img.pixels() is width * height * 4 bytes
val out  = encode_rgba(px, 640, 480,           // &Encoded; out.bytes() is a whole .avif file
                       quality = 60, speed = 6, chroma = Yuv420)?
```

**`probe` decodes nothing**, so it is the call for an image's dimensions, and the one to make before
decoding a file from somebody else: a few hundred bytes can ask for 268 million pixels, which is a
gigabyte of RGBA.

## The API

| | |
|---|---|
| `probe(data)` | an `Info`; see below |
| `is_avif(data)` | whether the file-type box names AVIF, and nothing else |
| `decode_rgba(data)` / `decode_rgb(data)` | a `&Image` holding libavif's pixels |
| `decode_rgba_into(data, dst, stride)` / `decode_rgb_into(…)` | the pixels into a slice you own |
| `encode_rgba(px, w, h, quality, alpha_quality, speed, chroma, threads, stride)` | a `&Encoded` holding a whole `.avif` |
| `encode_rgb(px, w, h, quality, speed, chroma, threads, stride)` | the same from three channels |
| `Image.pixels()` `.width` `.height` `.channels` `.len()` | |
| `Encoded.bytes()` `.len()` | |
| `version()` `max_dimension()` `max_pixels()` | `"1.4.2"`, `32768`, `268435456` |

`Info` holds `width`, `height`, `depth`, `chroma`, `has_alpha`, `frames`, `quarter_turns`, `mirror`,
`cropped`, `has_icc` and `srgb`, and answers `rgba_len()`, `rgb_len()`, `display_width()` and
`display_height()`.

## The encoder's settings

| | range | default | |
|---|---|---|---|
| `quality` | 0 to 100 | 60 | the colour. libavif's own scale, not a JPEG's |
| `alpha_quality` | 0 to 100 | 100 | 100 keeps every alpha value exactly |
| `speed` | 0 to 10 | 6 | 0 is the slowest and the smallest, 10 the fastest |
| `chroma` | `Yuv444` `Yuv422` `Yuv420` `Yuv400` | `Yuv444` | how much colour detail is kept. `Yuv420` is usual for photographs; `Yuv400` is grey |
| `threads` | 1 to 64 | 1 | another count may give a slightly different file |
| `stride` | | 0 | bytes from one row to the next; 0 is packed |

**A `quality` of 100 is not lossless**, because the conversion from RGB to brightness and colour
difference rounds. **Four channels whose alpha is 255 throughout are written without an alpha
channel**, and decode the same.

Pixels are labelled sRGB. Alpha is not premultiplied, going in or coming out.

## What a decode leaves to you

**Rotation, mirroring and cropping are reported and not applied.** An AVIF can ask its viewer for any
of the three. The pixels are the stored ones; `display_width()` and `display_height()` give the shape
after the rotation.

**Colours are not converted.** Pixels are in the image's own colour space, at eight bits a channel
whatever the file's depth. `Info.srgb` is false where a re-encode, which is labelled sRGB, would shift
the colours.

**`decode_rgb` composites a transparent image over black**, which is libavif's way. For any other
background, take `decode_rgba` and composite. (`sh.sysl.libwebp` drops the alpha instead.)

**An animation is `Error.Animated`**, rather than its first frame passed off as the image. `probe`
answers for one, with the number of frames.

## Errors

Every call answers a `Result`. An `Error` prints as a sentence, and the ones that begin inside
libavif carry its own account of what it found.

| | |
|---|---|
| `NotAvif` | the bytes do not open as an AVIF file |
| `Truncated` | the input stops before the image does |
| `Corrupt(detail)` | the container or the image is damaged, or it is over libavif's size limits |
| `Animated` | more than one frame |
| `Unsupported(detail)` | this build of libavif cannot do it — for one, it has no AV1 encoder |
| `Dimensions(w, h)` | a side outside 1 to 32768, or more than 268435456 pixels |
| `Shape(needed)` | the slice is shorter than the dimensions say, or the stride narrower than a row |
| `Setting(name, value, lowest, highest)` | an encoder setting outside its range |
| `NoMemory` | libavif could not allocate |
| `Failed(detail)` | anything else libavif reports |

**`Truncated` is partly this package's own work.** libavif reports most cut files as damaged. Here the
file's own boxes are measured against what was handed over, so a partial download can be told from a
corrupt file.

## Requirements

libavif **1.0 or later**, with its headers, and built with an AV1 encoder if you mean to encode.

```
brew install libavif
sudo apt install libavif-dev
sudo pacman -S libavif
```

The build needs no flags: `pkg-config` is asked where the library is. A consumer's own Homebrew
formula wants `depends_on "libavif"`. Every struct member this package declares is checked against
the installed header at compile time, so a libavif that lays them out differently stops the build.

`requires { heap = true }`, because libavif allocates and has no hook for doing otherwise. Nothing
here opens a file, reads a clock or touches a socket.

## Testing

```
sysl test .
SYSL_EXTRA_CFLAGS="-fsanitize=address -g" sysl test .
```

32 tests, no network. Beyond round trips, they cut a file at every length, damage every byte of one
three ways, and rewrite the dimensions a container claims.

**Two of the readers it is checked against share no container code with libavif**: `ffmpeg`, which has
its own demuxer, and macOS's `sips`. Both read back the pixels that went in. `avifenc` is libavif's own
command and answers another question — whether each setting reaches the encoder — by producing the same
pixels and the same number of bytes at six combinations of settings. These are skipped where the
programs are not installed.

Each check was seen to fail by breaking what it checks. One thing no test sees is whether `threads` is
used; measured by hand, a noisy 2048 × 2048 image took 2.8 s on one thread and 0.7 s on eight.

**AddressSanitizer covers the sysl half only.** libavif arrives compiled, so its own code is not
instrumented.

## What is deliberately not bound

**Lossless encoding.** It takes a different colour matrix, and a PNG or a lossless WebP is usually the
smaller file.

**Writing and reading animations, layered and grid images.** Each is a sequence of calls on a live
encoder or decoder rather than one call, with its own ownership. (A still image stored as a grid or in
layers decodes like any other.)

**EXIF, XMP and the contents of an ICC profile.** This package carries pixels. `Info.has_icc` says a
profile is there.

**Encoding above eight bits, HDR light levels and gain maps.** The input here is eight bits a channel,
which has nothing to put in them. Deeper files decode, to eight bits.

**Encoder tuning**: tiling, codec choice, codec-specific options and the deprecated quantizer pairs.
`quality` and `speed` are libavif's own summary of them.

**libavif's looser parsing.** Its strict checks stay on, so a file that some viewers forgive may be
`Corrupt` here, with `[Strict]` in the detail.

**Its file and callback readers and its image scaler.** A program has its own way to read a file, and
`sh.sysl.stb` has a resizer.

**The YUV planes and the other channel orders.** RGB and RGBA are what callers have.
