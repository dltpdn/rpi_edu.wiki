
[https://github.com/jacksonliam/mjpg-streamer](https://github.com/jacksonliam/mjpg-streamer)

# Installing build tools
```
sudo apt update
sudo apt-get install cmake libjpeg8-dev
```

# Getting source.
```
git clone https://github.com/jacksonliam/mjpg-streamer.git
```

# Build and Install
```
cd mjpg-streamer-experimental
make
sudo make install
```

# Run
```
export LD_LIBRARY_PATH=.
./mjpg_streamer -o "output_http.so -w ./www" -i "input_raspicam.so"
```