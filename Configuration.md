## Interfaces

## Parameters

### Raw

This module defines the format and interface that will provide the RAW data from the microphones. Here are the elements to define:

| Parameter  | Type | Description                                                | User tuned |
|------------|------|------------------------------------------------------------|------------|
| fS         | uint | Sample rate in samples/sec                                 | Yes        |
| hopSize    | uint | Number of samples acquired on each channel at each frame   | Yes        |
| nBits      | uint | Number of bits per sample (must be either 8, 16, 24 or 32) | Yes        |
| nChannels  | uint | Number of audio channels                                   | Yes        |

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
### Stationnary Noise Estimation
### Sound Source Localization
### Sound Source Tracking
### Sound Source Separation
### Sound Source Classification