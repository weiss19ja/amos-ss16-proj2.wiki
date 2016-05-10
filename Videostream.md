#Videostream

### Start Videostreaming

To start the streaming 'openstream.sh' need to be executed.

### Stream Properties

Resolution: xxx  
Frames per Second: yyy  
Codec: zzz  
Accessible via Port: 0000

### Steaming via netcat and mplayer

Creating a peer-to-peer stream from the pi's camera to a target pc.  
The delay of the camera stream was less than 1 second.  
But the problem with this solution is that it's only possible to stream at exactly one pc.  

#### On the pi:
`sudo apt-get install netcat`  
`raspivid -t 0 -o - | nc 192.168.178.20 5001`

#### On the target pc:
`sudo apt-get install mplayer netcat`  
`nc -l -p 5001 | mplayer -fps 31 -cache 1024 -`
