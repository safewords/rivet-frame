# rivet-frame

The value types the **[rivet](https://crates.io/crates/rivet-transcoder)**
codec and container layers agree on: `StreamInfo`, `VideoCodec`, `VideoFrame`,
`PixelFormat`, `ColorSpace`, `TransferFn`, `ColorMetadata` (+ HDR static
metadata) and `EncodedPacket`, plus `pixel_format` — the bitstream
introspection (AV1 sequence header, H.264/HEVC SPS, MPEG-2) the demuxers use
to learn a stream's pixel format — and `hdr_sei`, which reads HDR10 static
metadata from H.264 / HEVC SEI messages. Imported as `frame`.

It exists so that `rivet-container` — the demuxers and muxers — does not have
to depend on `rivet-codec`, whose GPU FFI (`dlopen`), NVML and audio-codec
dependencies cannot build for `wasm32-unknown-unknown`. With the types here,
`rivet-container` builds for wasm and a browser can demux MP4/fMP4/MKV/TS
straight into a WebAssembly decoder.

`rivet-codec` re-exports everything at its old paths (`codec::frame::*`,
`codec::pixel_format::*`, `codec::encode::EncodedPacket`, `codec::hevc_sei`),
so nothing that already compiles changes.

## Committing

Formatting, clippy (with its pedantic lints) and the tests are checked before
a commit, so that what is pushed has passed them. Turn the hook on once in
each clone:

```sh
git config core.hooksPath .githooks
```

It runs the commands in [`.githooks/checks`](.githooks/checks) when a commit
stages something they could judge, and refuses the commit at the first that
fails.
