# Required packages

The following packages are required for compiling linHPSDR:

  <pre>sudo apt install libfftw3-dev libgtk-3-dev libasound2-dev libpulse-dev libusb-1.0-0-dev libsoundio-dev</pre>

The following packages are required if SOAPYSDR is enabled in the Makefile:

  <pre>sudo apt install libsoapysdr-dev</pre>

# Create a directory to clone wdsp and linhpsdr into.

<pre>mkdir ~/github</pre>

# WDSP

linHPSDR uses the WDSP dsp library which needs to be downloaded and compiled.

<pre>cd ~/github
git clone https://github.com/g0orx/wdsp.git
cd wdsp
make -j4
sudo make install</pre>

# Download and Compile linhpsdr

<pre>cd ~/github
git clone https://github.com/g0orx/linhpsdr.git
cd linhpsdr
make clean
make -j4
sudo make install</pre>

# update wdsp or linhpsdr source tree

<pre>cd ~/github/wdsp
git pull
cd ~/github/linhpsdr
git pull</pre>

If there are no source changes then you should see 'Already up-to-date.' displayed.  If there are any changes then it will download them and you should then run 'make clean;make -j4;sudo make install' in each directory one that has changes.

