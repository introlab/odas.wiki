![Analytics](https://ga-beacon.appspot.com/UA-27707792-4/github-installation?pixel) 
## Prerequisites

You will need CMake, GCC and the following external libraries:

FFTW:

```
sudo apt-get install libfftw3-dev
```

LibConfig:

```
sudo apt-get install libconfig-dev
```

ALSA:

```
sudo apt-get install libasound2-dev
```

PulseAudio:

```
sudo apt-get install libpulse-dev
```

## Installing

Clone the project:

```
git clone https://github.com/introlab/odas.git
```

Create a folder to build the project:

```
cd odas
mkdir build
cd build
```

Run CMake (in the build directory) :

```
cmake ../
```

Compile the project:

```
make
```
