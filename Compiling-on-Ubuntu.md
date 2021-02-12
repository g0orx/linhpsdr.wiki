# Required packages

The following packages are required for compiling linHPSDR:

  `sudo apt install libfftw3-dev libgtk-3-dev libasound2-dev libpulse-dev libusb-1.0-0-dev libsoundio-dev`

The following packages are required if SOAPYSDR is enabled in the Makefile:

  `sudo apt install libsoapysdr-dev`

# WDSP

linHPSDR uses the WDSP dsp library which needs to be downloaded and compiled.

`git clone https://github.com/g0orx/wdsp.git`<br/>
`cd wdsp`<br/>
`make`<br/>
`sudo make install`

# Compile pihpsdr

<pre>cd ~/github/linhpsdr
make clean
make -j4
sudo make install</pre>

