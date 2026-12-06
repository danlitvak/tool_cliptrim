# Third-party notices

## FFmpeg

`src-tauri/bin/ffmpeg-x86_64-pc-windows-msvc.exe` and `src-tauri/bin/ffprobe-x86_64-pc-windows-msvc.exe`
are unmodified copies of FFmpeg's `ffmpeg` and `ffprobe` programs. ClipTrim runs them as separate
programs (Tauri sidecars) and does not link against them.

- **Version:** `2026-02-18-git-52b676bb29-essentials_build-www.gyan.dev`, the Windows "essentials"
  build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/).
- **Copyright:** (c) 2000-2026 the FFmpeg developers.
- **License:** GNU General Public License, version 3. The build is configured with `--enable-gpl
  --enable-version3`, and gyan.dev states that its builds are licensed as GPLv3. The full license
  text is in [`licenses/GPL-3.0.txt`](licenses/GPL-3.0.txt).
- **Source code:** FFmpeg commit
  [`52b676bb29`](https://github.com/FFmpeg/FFmpeg/commit/52b676bb29e9ea6af1b84a9fe7f35ad99a7502f0),
  also available from the official repository at <https://git.ffmpeg.org/ffmpeg.git>. The external
  libraries compiled into the build are listed in the configuration below; each is available from
  its own project.

Build configuration, as printed by `ffmpeg -version` (identical for `ffprobe`):

```
--enable-gpl --enable-version3 --enable-static --disable-w32threads --disable-autodetect 
--enable-cairo --enable-fontconfig --enable-iconv --enable-gnutls --enable-libxml2 --enable-gmp 
--enable-bzlib --enable-lzma --enable-zlib --enable-libsrt --enable-libssh --enable-libzmq 
--enable-avisynth --enable-sdl2 --enable-libwebp --enable-libx264 --enable-libx265 
--enable-libxvid --enable-libaom --enable-libopenjpeg --enable-libvpx --enable-mediafoundation 
--enable-libass --enable-libfreetype --enable-libfribidi --enable-libharfbuzz 
--enable-libvidstab --enable-libvmaf --enable-libzimg --enable-amf --enable-cuda-llvm 
--enable-cuvid --enable-dxva2 --enable-d3d11va --enable-d3d12va --enable-ffnvcodec 
--enable-libvpl --enable-nvdec --enable-nvenc --enable-vaapi --enable-openal --enable-libgme 
--enable-libopenmpt --enable-libopencore-amrwb --enable-libmp3lame --enable-libtheora 
--enable-libvo-amrwbenc --enable-libgsm --enable-libopencore-amrnb --enable-libopus 
--enable-libspeex --enable-libvorbis --enable-librubberband
```

ClipTrim's own source code is not covered by this notice.
