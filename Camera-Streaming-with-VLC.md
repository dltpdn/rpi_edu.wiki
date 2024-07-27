# Install VLC on Raspberry Pi
```
sudo apt-get update
sudo apt-get install vlc
```

# Run on Raspberry Pi
```
raspivid -o - -t 0 -n | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8554/}' :demux=h264
```

# Open VLC on PC(Windows)
* Media > Open Network Stream
* URL: `rstp://123.45.6:85545/` > Play
