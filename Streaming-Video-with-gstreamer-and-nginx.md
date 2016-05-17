We've tried ffmpeg, vlc, raspivid, nc, uv4l, crtmpserver ... might as well try gstreamer too! Gstreamer provides hardware accelerated video encoding on the Pi (via OpenMAX).

## Setup

First, install gstreamer-1.0 from the Raspbian repositories. Be sure to install gstreamer **1.0**, not **0.10** as the latter version does not provide hardware acceleration.

Next, we need to install nginx with the rtmp-server add-on. Unfortunately, the packaged version of nginx in the Raspbian repositories does not come with the add-on. So we need to compile it manually. For this step, please refer to the official manuals [for nginx-rmtp](https://github.com/arut/nginx-rtmp-module/wiki/Tutorial).

## Configuration

After `make && sudo make install`ing nginx, I used [this](https://gist.github.com/m-hofmann/d4a53b0a2e2bc7ccef5947eb640cb8e1) config file `/etc/nginx/nginx.conf`.

Start nginx. It should now be listening for a video transmission from localhost on port 1935. 