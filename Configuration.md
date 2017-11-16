## Interfaces

## Parameters

### Raw

This module defines the format and interface that will provide the RAW data from the microphones. Here are the elements to define:

| Parameter  | Format           | Description                                                           |
|------------|------------------|-----------------------------------------------------------------------|
| fS         | unsigned integer | Sample rate in samples/sec                                            |
| hopSize    | unsigned integer | Number of samples acquired on each channel at each frame in time      |
| nBits      | unsigned integer | Number of bits to encode the samples (must be either 8, 16, 24 or 32) |
| nChannels  | unsigned integer | Number of audio channels                                              |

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