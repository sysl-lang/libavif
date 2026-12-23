# libavif

**AVIF for sysl.** AVIF is a still image compressed by AV1, a video codec, inside a HEIF container.
It is smaller than JPEG and WebP at the same quality, it carries an alpha channel, and it takes far
longer to write than either.

*An independent sysl package for libavif. It is not affiliated with or endorsed by libavif's authors or trademark holders.*

```
dependencies {
  libavif { git = "github.com/sysl-lang/libavif", version = "0.2.1" }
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
| `transformed(px, info, channels, stride)` | a `Picture`: a copy with the file's crop, rotation and mirroring applied |
| `encode_rgba(px, w, h, quality, alpha_quality, speed, chroma, threads, stride, icc, cicp)` | a `&Encoded` holding a whole `.avif` |
| `encode_rgb(px, w, h, quality, speed, chroma, threads, stride, icc, cicp)` | the same from three channels |
| `Image.pixels()` `.width` `.height` `.channels` `.len()` `.info` `.transformed()` | |
| `Picture.pixels()` `.width` `.height` `.channels` `.len()` | |
| `Encoded.bytes()` `.len()` | |
| `version()` `max_dimension()` `max_pixels()` | `"1.4.2"`, `32768`, `268435456` |

`Info` holds `width`, `height`, `depth`, `chroma`, `has_alpha`, `frames`, `crop`, `quarter_turns`, `mirror`,
`icc` and `cicp`, and answers `cropped`, `has_icc`, `srgb`, `rgba_len()`, `rgb_len()`, `display_width()` and
`display_height()`. `probe`, `decode_rgba_into` and `Image.info` all answer the same one.

## The encoder's settings

| | range | default | |
|---|---|---|---|
| `quality` | 0 to 100 | 60 | the colour. libavif's own scale, not a JPEG's |
| `alpha_quality` | 0 to 100 | 100 | 100 keeps every alpha value exactly |
| `speed` | 0 to 10 | 6 | 0 is the slowest and the smallest, 10 the fastest |
| `chroma` | `Yuv444` `Yuv422` `Yuv420` `Yuv400` | `Yuv444` | how much colour detail is kept. `Yuv420` is usual for photographs; `Yuv400` is grey |
| `threads` | 1 to 64 | 1 | another count may give a slightly different file |
| `stride` | | 0 | bytes from one row to the next; 0 is packed |
| `icc` | an ICC profile | none | embedded byte for byte |
| `cicp` | `Some(Cicp(…))` | `None` | the colour codes to write |

**A `quality` of 100 is not lossless**, because the conversion from RGB to brightness and colour
difference rounds. `cicp = Some(Cicp(1, 13, matrix = 0))` leaves that conversion out, and with it a `quality`
of 100 at `Yuv444` is lossless. **Four channels whose alpha is 255 throughout are written without an alpha
channel**, and decode the same.

Alpha is not premultiplied, going in or coming out.

## Colour

A file says what its colours mean in either or both of two ways, and `Info` has them both.

**`icc` is the embedded ICC profile**, byte for byte, and empty where there is none. Nothing has checked
it: it is whatever the file held.

**`cicp` is four code numbers** from ITU-T H.273: `primaries`, `transfer`, `matrix` and `full_range`.
`avifenc` writes the same as `--cicp 1/13/6`. A file always has some, and 2 means "unspecified".

| `primaries` / `transfer` | |
|---|---|
| 1 / 13 | sRGB |
| 2 / 2 | unspecified, which a browser takes for sRGB |
| 12 / 13 | Display P3 |
| 9 / 16 | BT.2020 with the PQ curve (HDR) |

**Where there is a profile, it wins**: `cicp.primaries` and `cicp.transfer` are then to be ignored. That is
what libavif's header asks for ("be sure to check for the existence of one before relying on the values
listed here"). `matrix` and `full_range` describe how the file stores its pixels, profile or not, and a
decode has already used them. Where the container and the AV1 image inside it have different codes, the
container's are reported, as MIAF (ISO/IEC 23000-22, 7.3.6.4) requires.

**Pixels are never converted.** They are in the image's own colour space, so a copy has to carry the
label along:

```sysl
val img = decode_rgba(bytes)?
val out = encode_rgba(img.pixels(), img.width, img.height,
                      icc = img.info.icc, cicp = Some(img.info.cicp.for_pixels()))?
```

`for_pixels()` keeps the colour space and drops the original's `matrix` and `full_range`, which describe
planes that no longer exist and may not be possible at another `chroma`.

| given to an encode | codes written | |
|---|---|---|
| neither | 1/13/6, full range | sRGB |
| `icc` | 2/2/6, full range | the profile is the answer, and the codes do not contradict it |
| `cicp` | the ones given | |
| both | the ones given | a reader goes by the profile |

An encode checks the header of a profile, and refuses one that is cut short or is for another kind of
pixel: `Yuv400` takes a grey profile and the others an RGB one. **So a grey image's profile goes only with
`chroma = Yuv400`**, although its pixels decode as RGB. `Info.srgb` is true where there is no profile and
the codes are sRGB's or unspecified, which is where a copy needs no label.

## Crop, rotation and mirroring

An AVIF can ask its viewer for any of the three. **A decode reports them and does not apply them**; the
pixels are the stored ones. `transformed()` applies them:

```sysl
val picture = decode_rgba(bytes)?.transformed()?   // picture.pixels(), picture.width, picture.height
```

**The order is the crop, then the rotation, then the mirroring**, and MIAF (7.3.6.7), which AVIF is built
on, allows no other. So:

- `crop` is an `Option[Crop]`: `x`, `y`, `width` and `height` in whole pixels from the top left **of the
  stored image**, before it is turned
- `quarter_turns` is 0 to 3, **anticlockwise**
- `mirror` exchanges the sides or the top and bottom **of the image already turned**

`display_width()` and `display_height()` are the size after all three, and the size `transformed` answers.
For pixels decoded into a slice of your own, call `transformed(px, info, channels, stride)`.

The file holds a crop as fractions about the centre, and libavif converts it. **A crop that is malformed,
falls between pixels or leaves the image makes the file `Corrupt`**, with the reason in the detail, from
`probe` as from a decode. (libavif before 1.2 also refuses an odd `x` in a `Yuv420` or
`Yuv422` image and an odd `y` in a `Yuv420` one, and before 1.0.2 an odd `width` or `height` in the same
places. The format has since allowed them.)

## What a decode leaves to you

**The crop, the rotation and the mirroring**, and **the colours**: the two sections above. Pixels have eight
bits a channel whatever the file's depth.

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
| `Corrupt(detail)` | the container, the image or its crop is damaged, or it is over libavif's size limits |
| `Animated` | more than one frame |
| `Unsupported(detail)` | this build of libavif cannot do it: it has no AV1 encoder, or no conversion for the `matrix` asked for |
| `Dimensions(w, h)` | a side outside 1 to 32768, or more than 268435456 pixels |
| `Shape(needed)` | the slice is shorter than the dimensions say, or the stride narrower than a row |
| `Setting(name, value, lowest, highest)` | an encoder setting outside its range |
| `Profile(detail)` | the ICC profile given to an encode is not one, or is for another kind of pixel |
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

54 tests, no network. Beyond round trips, they cut a file at every length, damage every byte of one
three ways, and rewrite the dimensions a container claims. Every image and ICC profile in them is made by
the tests themselves, so there are no fixture files from anywhere else.

**Two of the readers it is checked against share no container code with libavif**: `ffmpeg`, which has
its own demuxer, and macOS's `sips`. Both read back the pixels that went in. `avifenc` is libavif's own
command and answers another question — whether each setting reaches the encoder — by producing the same
pixels and the same number of bytes at six combinations of settings.

**The crop, the rotation and the mirroring are checked against `avifdec` and ImageMagick**, in twenty-four
combinations. ImageMagick reads through libheif, a second implementation, and also extracts the ICC
profile. `ffprobe` reads back the colour codes. All of these are skipped where the programs are not
installed. Two of the programs do less in older versions: `ffmpeg` reads an AVIF's alpha from 7.0, and
`avifdec` applies a crop, a rotation or a mirroring from 1.4, so before that it is held to the stored pixels.

Each check was seen to fail by breaking what it checks. One thing no test sees is whether `threads` is
used; measured by hand, a noisy 2048 × 2048 image took 2.8 s on one thread and 0.7 s on eight.

**AddressSanitizer covers the sysl half only.** libavif arrives compiled, so its own code is not
instrumented.

**The suite runs on libavif 1.0 and on the current one** at every push: Ubuntu 24.04's package is 1.0, and
Homebrew's is the latest.

## What is deliberately not bound

**Writing and reading animations, layered and grid images.** Each is a sequence of calls on a live
encoder or decoder rather than one call, with its own ownership. (A still image stored as a grid or in
layers decodes like any other.)

**EXIF and XMP.** This package carries pixels and what they mean. A rotation in EXIF is not the file's
rotation: `quarter_turns` and `mirror` are.

**Colour conversion.** An ICC profile is handed over and not interpreted.

**Writing a crop, a rotation or a mirroring.** The pixels can be moved before they are encoded.

**Encoding above eight bits, HDR light levels and gain maps.** The input here is eight bits a channel,
which has nothing to put in them. Deeper files decode, to eight bits.

**Encoder tuning**: tiling, codec choice, codec-specific options and the deprecated quantizer pairs.
`quality` and `speed` are libavif's own summary of them.

**libavif's looser parsing.** Its strict checks stay on, so a file that some viewers forgive may be
`Corrupt` here, with `[Strict]` in the detail.

**Its file and callback readers and its image scaler.** A program has its own way to read a file, and
`sh.sysl.stb` has a resizer.

**The YUV planes and the other channel orders.** RGB and RGBA are what callers have.
