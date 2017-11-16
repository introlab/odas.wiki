## Interfaces

## Parameters

### Raw

This module defines the format and interface that will provide the RAW data from the microphones. Here are the elements to define:

| Paramter   | Format           | Description |
|------------|------------------|-------------|
| fS         | unsigned integer |             |
| hopSize    | unsigned integer |             |
| nBits      | unsigned integer |             |
| nChannels  | unsigned integer |             |

#### Sample rate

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