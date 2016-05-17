We've tried ffmpeg, vlc, raspivid, nc, uv4l, crtmpserver ... might as well try gstreamer too! Gstreamer provides hardware accelerated video encoding on the Pi (via OpenMAX).

## Setup

First, install gstreamer-1.0 from the Raspbian repositories. Be sure to install gstreamer **1.0**, not **0.10** as the latter version does not provide hardware acceleration.

Next, we need to install nginx with the rtmp-server add-on. Unfortunately, the packaged version of nginx in the Raspbian repositories does not come with the add-on. So we need to compile it manually. For this step, please refer to the official manuals [for nginx-rmtp](https://github.com/arut/nginx-rtmp-module/wiki/Tutorial).

## Configuration

After `make && sudo make install`ing nginx, I used [this](https://gist.github.com/m-hofmann/d4a53b0a2e2bc7ccef5947eb640cb8e1) config file `/etc/nginx/nginx.conf`.

Start nginx. It should now be listening for a video transmission from localhost on port 1935. To provide the video stream we can use the following video pipeline:
    
    gst-launch-1.0 v4l2src device=/dev/video0 ! "video/x-raw,format=I420,width=640,height=480,framerate=30/1" ! decodebin ! queue ! videoconvert ! omxh264enc ! "video/x-h264,stream-format=byte-stream,profile=baseline,low-latency=true,control-rate=variable,target-bitrate=5000000" ! h264parse ! flvmux streamable=true name=mux ! rtmpsink location="rtmp://localhost:1935/example/live live=1"

Note the use of the encoder `omxh264enc` for hardware acceleration.

## Accessing the RTMP stream

I manage to view the stream in VLC by opening `rtmp://<raspberrypi-hostname>/example/live`. Unfortunately I experienced a delay of approximately 6 seconds. 

## Using DASH (theoretical approach)

If you read the nginx configuration above, you should notice that nginx is set up to provide DASH video. DASH allows live streaming to HTML5 enabled browsers that run a Javascript application. 

I set up an example HTML file that utilizes the [Dash.js](https://github.com/Dash-Industry-Forum/dash.js) project:

    <!DOCTYPE html5>
    <script src="http://cdn.dashjs.org/latest/dash.all.min.js"></script>
    <style>
        video {
           width: 640px;
           height: 360px;
        }
    </style>
    <body>
       <div>
           <video data-dashjs-player autoplay src="http://raspberrypi2.local/dash/live.mpd" controls></video>
       </div>
    </body>

This is where our luck is over. The file `/dash/live.mpd` exists and contains stream information (you can investigate it using `curl`). However, Dash.js cannot play any video :(