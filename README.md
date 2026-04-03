# PS3 Remote Play Chiaki Port

This repository contains an ongoing effort to port the PS3 Remote Play logic (originally from `open-rp`) to a modern C++ library (`libps3rp`) suitable for integration into modern clients like Chiaki-NG or Android.

## Current State
- **Authentication & Crypto:** Isolated and ported (`auth_crypto_isolated.cpp`, `stream_crypto.cpp`).
- **AV Decoder:** A modern C++ wrapper (`av_decoder.cpp`/`av_decoder.h`) has been implemented using up-to-date FFmpeg APIs (`avcodec_send_packet` / `avcodec_receive_frame`), replacing the deprecated `open-rp` FFmpeg logic.
- **Test Client:** Currently, this builds as a shared library (`libps3rp.so`). There is no standalone standalone executable/client yet to test the full loop natively on Linux out of the box.

## Next Steps
- Write a simple Linux CLI testing client that links against `libps3rp.so` to verify the end-to-end connection, authentication, and AV streaming without needing the full Chiaki frontend.
