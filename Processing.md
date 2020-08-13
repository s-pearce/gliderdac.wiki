At this time for the `gliderdac` code, there is only processing for a select few instruments aside from the CTD that are instruments on OOI gliders.
* WETLabs/Seabird ECO puck sensors with backscatter at any wavelength chlorophyll, or CDOM
* Oxygen Optode Aanderaa 4831/4330, although other Aanderaa Optode models would likely use the same calculation.
* Biospherical PAR QSP

The only processing currently controllable without editing the code yourself is:
* Backscatter calculation from raw counts or sr-1 m-1
* Re-calculation of Oxygen from calibrated phase
* Re-calculation of Chlorophyll from raw counts
* Re-calculation of CDOM from raw counts
* Re-calculatino of PAR from raw voltage

The inputs to these are achieved by a "processing" argument dictionary added to a definition section in the sensor_defs.json configuration file.
See the instructions in the code repository for how to apply the processing above.
[How to process instructions](https://github.com/s-pearce/gliderdac/tree/master/instructions)

Coming Soon:
In an upcoming major code revision (which may end up as a separate package) the ability to generically add any custom processing for any variable will be available.