We've tried ffmpeg, vlc, raspivid, nc, uv4l, crtmpserver ... might as well try gstreamer too! Gstreamer provides hardware accelerated video encoding on the Pi (via OpenMAX).

## Setup

First, install gstreamer-1.0 from the Raspbian repositories. Be sure to install gstreamer **1.0**, not **0.10** as the latter version does not provide hardware acceleration.