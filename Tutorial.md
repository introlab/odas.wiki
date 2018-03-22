![Analytics](https://ga-beacon.appspot.com/UA-27707792-4/github-tutorial?pixel) 
Under construction.

## Choosing a microphone array

One of the pros of ODAS is that it can work with microphone arrays of various geometries and sizes.
The geometry of the microphone array must be provided to the library via the configuration file read when ODAS is launched.
Generally speaking, there are three types of arrays: arrays that span a line, a plane, and the 3d space.
The shape of your array will influence the space in which ODAS can perform sound source localization and tracking.

#### Spanning a line

When the microphone array spans a line, the direction of arrival of the sound source can only be estimated on an arc from 0 to 180 degrees:

![Line span](https://raw.githubusercontent.com/introlab/odas/master/images/tutorial/scan_array_line.svg)

#### Spanning a plane

When the microphone array spans a plane, the direction of arrival of the sound source can only be estimated on a half sphere:

![Plane span](https://raw.githubusercontent.com/introlab/odas/master/images/tutorial/scan_array_plane.svg)

#### Spanning all 3d space