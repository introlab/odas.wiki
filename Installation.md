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
## Installing

Clone the project:

```
git clone https://github.com/introlab/odas.git --branch=dev
```

Create a folder to build the project:

```
mkdir build
cd build
```

Run CMake:

```
cmake ../
```

Compile the project:

```
make
```
