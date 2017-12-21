**Table of content**
* Interfaces
* Parameters
  * [Raw](#raw)
  * [Mapping](#mapping)
  * [General](#general)
  * [Stationnary Noise Estimation](#stationnary-noise-estimation)
  * [Sound Source Localization](#sound-source-localization)
  * [Sound Source Tracking](#sound-source-tracking)
  * [Sound Source Separation](#sound-source-separation)
  * [Sound Source Classification](#sound-source-classification)

## Interfaces

## Parameters

### Raw

This module defines the format and interface that will provide the RAW data from the microphones. Here are the elements to define:

| Parameter  | Type | Description                                                |
|:-----------|:-----|:-----------------------------------------------------------|
| fS         | uint | Sample rate in samples/sec                                 |
| hopSize    | uint | Number of samples acquired on each channel at each frame   |
| nBits      | uint | Number of bits per sample (must be either 8, 16, 24 or 32) |
| nChannels  | uint | Number of audio channels                                   |

#### Example

Here is an example with a sample rate of 44100 samples/sec, a hop size of 512 samples, 16 bits signed samples and 8 channels:

```
raw: 
{

    fS = 44100;
    hopSize = 512;
    nBits = 16;
    nChannels = 8; 

    interface: {
        type = "file";
        path = "mics.raw";      
    }

}
```

### Mapping

### General

This module defines some general parameters that are used by most modules. Here are the elements to define:

| Parameter                   | Type  | Description                                                |
|:----------------------------|:------|:-----------------------------------------------------------|
| epsilon                     | float | _You should leave this parameter at 1E-20_                 |
| size.hopSize                | uint  | _You should leave this parameter at 128_                   |
| size.frameSize              | uint  | _You should leave this parameter at 256_                   |
| samplerate.mu               | uint  | _You should leave this parameter at 16000_                 |
| samplerate.sigma2           | float | _You should leave this parameter at 0.01_                  |
| mics.[_m_].mu.[0]           | float | Position mean in x of microphone _m_                       |
| mics.[_m_].mu.[1]           | float | Position mean in y of microphone _m_                       |
| mics.[_m_].mu.[2]           | float | Position mean in z of microphone _m_                       |
| mics.[_m_].sigma2.[0]       | float | Position variance in xx of microphone _m_                  |
| mics.[_m_].sigma2.[1]       | float | Position variance in xy of microphone _m_                  |
| mics.[_m_].sigma2.[2]       | float | Position variance in xz of microphone _m_                  |
| mics.[_m_].sigma2.[3]       | float | Position variance in yx of microphone _m_                  |
| mics.[_m_].sigma2.[4]       | float | Position variance in yy of microphone _m_                  |
| mics.[_m_].sigma2.[5]       | float | Position variance in yz of microphone _m_                  |
| mics.[_m_].sigma2.[6]       | float | Position variance in zx of microphone _m_                  |
| mics.[_m_].sigma2.[7]       | float | Position variance in zy of microphone _m_                  |
| mics.[_m_].sigma2.[8]       | float | Position variance in zz of microphone _m_                  |
| mics.[_m_].direction.[0]    | float | Direction in x of microphone _m_                           |
| mics.[_m_].direction.[1]    | float | Direction in y of microphone _m_                           |
| mics.[_m_].direction.[2]    | float | Direction in z of microphone _m_                           |
| mics.[_m_].angle.[0]        | float | Maximum angle at which gain is 1 for microphone _m_        |
| mics.[_m_].angle.[1]        | float | Minimum angle at which gain is 0 for microphone _m_        |
| spatialfilter.direction.[0] | float | Direction in x for space search                            |
| spatialfilter.direction.[1] | float | Direction in y for space search                            |
| spatialfilter.direction.[2] | float | Direction in z for space search                            |
| spatialfilter.angle.[0]     | float | Maximum angle at which gain is 1 for space search          |
| spatialfilter.angle.[1]     | float | Minimum angle at which gain is 0 for space search          |

### Stationnary Noise Estimation

This module stands for the stationnary noise estimation by Minima Control Recursive Averaging (MCRA):

| Parameter  | Type  | Description                                                |
|:-----------|:------|:-----------------------------------------------------------|
| b          | uint  | _You should leave this parameter at 3_                     |
| alphaS     | float | _You should leave this parameter at 0.1_                   |
| L          | uint  | _You should leave this parameter at 150_                   |
| delta      | float | _You should leave this parameter at 3.0_                   |
| alphaD     | float | _You should leave this parameter at 0.1_                   |

#### Example

```
# Stationnary noise estimation

sne:
{
    
    b = 3;
    alphaS = 0.1;
    L = 150;
    delta = 3.0;
    alphaD = 0.1;

}
```

### Sound Source Localization

### Sound Source Tracking

### Sound Source Separation

### Sound Source Classification
