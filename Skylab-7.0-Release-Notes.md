# jedi-bundle for SkyLab 7.0 - Release Notes

JCSDA SkyLab 7.0 is the seventh roll-up release that provides integrated Earth System Data Assimilation capability. 

This bundle is the main entry point to build the JEDI executables which are required by the SkyLab applications.

Integrated JEDI Code and Configuration (public)

* [JEDI-SKYLAB bundle v7.0](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/using/building_and_running/building_jedi.html)
JEDI applications are organized into high-level bundles that conveniently gather together all the required git repositories. 
* [FV3-JEDI v1.8.0](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/inside/jedi-components/fv3-jedi/index.html)
Interface between the generic components of the JEDI system and the fv3 atmospheric model, NOAH land surface model, and GFS aerosols, GEOS (with GOCART aerosols and CF chemistry), GCHP (GEOS-Chem) 
 * [SOCA v1.7.0](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/inside/jedi-components/soca/index.html)
Sea-ice, Ocean, and Coupled Assimilation (SOCA) is the interface between the marine components to Skylab
* [CRTM v3.1.0-skylabv7](https://github.com/JCSDA/crtm/wiki)
The Community Radiative Transfer Model (CRTM) is used for satellite radiance observation in Skylab. 
* [UFO v1.9.0](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/inside/jedi-components/ufo/index.html)
Unified Forward Operator (UFO) is used to relate the environmental observations to the model state for Skylab
* [IODA v2.8.0](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/inside/jedi-components/ioda/index.html)
Interface for Observation Data Access, with improved I/O performance for Skylab
* [OOPS v1.9.1](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/inside/jedi-components/oops/index.html)
Generic data assimilation applications that are used with all components of Skylab, including 4DEnVar with option for parallel decomposition in time.
* [SABER v1.9.0](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/latest/inside/jedi-components/saber/index.html)
Background error covariances used in the Skylab data assimilation applications.
* [VADER v1.6.0](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/inside/jedi-components/vader/index.html)
Generic variable changes used in the interface to the atmospheric and ocean models.