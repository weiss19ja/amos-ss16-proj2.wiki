# Browser-based solutions

## MPEG Streaming with jsmpeg

### Start Video Streaming

To start the streaming 'openstream.sh' need to be executed.

### Stream Properties

Resolution: 640 x 480 
Frames per Second: 24  
Codec: Mpeg1  
Accessible via Port: 8082

# Media Player based solutions

## Steaming via netcat and mplayer

Creating a peer-to-peer stream from the pi's camera to a target pc.  
The delay of the camera stream was less than 1 second.  
But the problem with this solution is that it's only possible to stream at exactly one pc.  

#### On the pi:
`sudo apt-get install netcat`  
`raspivid -t 0 -o - | nc 192.168.178.20 5001`

#### On the target pc:
`sudo apt-get install mplayer netcat`  
`nc -l -p 5001 | mplayer -fps 90 -cache 1024 -`


## Streaming video via VLC player

Another idea was to stream the video with vlc using RTSP.  
This way didn't work either because there was a minimum delay of about 3 while playing around with different parameters.  

#### Start the RTSP stream with vlc

`raspivid -o - -t 0 -n | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8554/}' :demux=h264`
 

## Streaming with the ffmpeg library

We also tried to create an flv or mp4 stream using the ffmpeg library as mplayer does.  
But we didn't get it to work properly.  
We still trying to figure out how mplayer does the encoding in time.
A video can be captured from the camera to the harddrive with the following command (after having installed ffmpeg successfully)
`raspivid -t 0 -w 960 -h 540 -fps 25 -b 500000 -o - | ffmpeg -i - -vcodec copy myVideo.mp4`


## Streaming with the RPi-Cam-Web-Interface
http://elinux.org/RPi-Cam-Web-Interface#RaspiMJPEG

This project also uses MJPEG, so it transfers pictures insteas of a video stream. It works quite well on the desktop-pc, but on the mobile phone the stream isn't too fluid.
Another problem with this one is, that there is no license included in the project folder.


## Streaming with Icecast
https://www.tmplab.org/wiki/index.php/Streaming_Video_With_RaspberryPi

Needs a server, so no solution for our purpose (Raspberry itself is too slow), also not Html5 compatible

## Streaming with Flask
http://videos.cctvcamerapros.com/raspberry-pi/how-to-setup-video-streaming-server.html

http://blog.miguelgrinberg.com/post/video-streaming-with-flask

Gives an image-stream, delay is okay.
But as always, no multi-client scenario possible. Very lightweight solution, however might cause problems on mobile devices due to huge amount of data.

## Streaming via RTSP-Server
https://github.com/mpromonet/h264_v4l2_rtspserver

Streams over RTSP, I can open it in VLC-Player, until now I only tried unicast.

Commands to install (you need to grab cmake first):

`sudo modprobe -v bcm2835-v4l2`

`sudo apt-get install liblivemedia-dev liblog4cpp5-dev`

`git clone https://github.com/mpromonet/h264_v4l2_rtspserver.git`

`cd h264_v4l2_rtspserver`

`cmake .`

`make install`

`h264_v4l2_rtspserver -H <height> -W <width> -F <fps>`

I chose the following parameters, the 15 frames per second still delivered a smooth image: `h264_v4l2_rtspserver -H 480 -W 640 -F 15`


After restarting the Pi, you need to execute `sudo modprobe -v bcm2835-v4l2` again before starting the server.

Access the stream from VLC-media-player: Open VLC, press Ctrl + N.
Now enter the adress the server printed out on start, should be something like: `rtsp://192.168.0.8:8554/unicast`
Important: Tick the little checkbox on the bottom to get the advanced options. There put the caching value to 0 ms. This way your delay will be smaller.

# Streaming solutions overview

| name  | multiple observer possible | problem
| ------------- | ------------- | ------------- |
| vlc | probably | needs extern software -> not in browser and not mobile |
| flash | probably | requires flash plugin -> not in mobile and depricated |
| jpeg | no | high bandwidth required |


-------------------------
