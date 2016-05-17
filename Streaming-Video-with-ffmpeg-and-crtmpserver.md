## Setup

To setup the streaming with ffmpeg and crtmpserver you have to follow this [manual](https://jankarres.de/2013/12/raspberry-pi-kamera-stream-broadcast-realisieren) to step 10. This manual explains how to setup and install ffmpeg and crtmpserver. To view the stream later you have also to install nginx and use the [video.js player](http://videojs.com/) to show the stream in a html page.

## Starting the live stream

If the setup is done as described in the [manual](https://jankarres.de/2013/12/raspberry-pi-kamera-stream-broadcast-realisieren) you could start the stream with the shell script which was created at the manual or with the following command:

	raspivid -t 0 -w 960 -h 540 -fps 25 -b 500000 -o - | ffmpeg -i - -vcodec copy -an -f flv -metadata streamName=myStream tcp://0.0.0.0:6666

This command starts the video stream and crtmpserver will grap the flash stream which is created by ffmpeg and send it to port 6666 as configured before in crtmpserver config.

## Accessing th RTMP stream

It is possible to access the live stream in multiple ways. For instance you could use the vlc player or you could use ffplay from ffmpeg:

        ffplay -an "rtmp://<IP-ADDRESS/HOSTNAME OF PI>/flvplayback/myStream live=1"

## Using Video.js player to view the stream on an html page

In the last step you could create a new html page on your running webserver, for example in nginx. Here are the content of the file I created to view the stream:

     <!DOCTYPE html>
      <head>
        <link href="http://vjs.zencdn.net/5.9.2/video-js.css" rel="stylesheet">

      </head>
      
      <body>
        <video id="my-video" class="video-js" controls preload="auto" width="640" height="264" data-setup="{}">
          <source src="rtmp://<IP-ADDRESS/HOSTNAME OF PI>/flvplayback/myStream" type='rtmp/flv'>
          <p class="vjs-no-js">
            To view this video please enable JavaScript, and consider upgrading to a web browser that
            <a href="http://videojs.com/html5-video-support/" target="_blank">supports HTML5 video</a>
          </p>
        </video>
      
        <script src="http://vjs.zencdn.net/5.9.2/video.js"></script>
      </body>
     </html>

If you now open the webpage in your browser you should be able to see the pi's video stream with a delay of about 1.5 seconds.

## Conclusion

The big problem with this solution is that we are using an flv flash stream. This method is working for almost all webbrowsers which are supporting flash video. But as you might know flash videos are not playable on mobile devices.
