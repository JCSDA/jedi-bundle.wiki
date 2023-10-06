# jedi-bundle for SkyLab 6.0 - Release Notes

JCSDA SkyLab 6.0 is the sixth roll-up release that provides integrated Earth System Data Assimilation capability via a unified end-to-end ecosystem including a single code build, workflow, data store, and diagnostics dashboard.

This bundle is the main entry point to build the JEDI executables which are required by the SkyLab applications.

Integrated JEDI Code and Configuration (public)

* [JEDI-SKYLAB bundle v6.0](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/using/building_and_running/building_jedi.html)
JEDI applications are organized into high-level bundles that conveniently gather together all the required git repositories. 
* [FV3-JEDI v1.7](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/inside/jedi-components/fv3-jedi/index.html)
Interface between the generic components of the JEDI system and the fv3 atmospheric model, NOAH land surface model, and GFS aerosols, GEOS-CF, GCHP (GEOS-Chem) 
* [SOCA v1.6](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/inside/jedi-components/soca/index.html)
Sea-ice, Ocean, and Coupled Assimilation (SOCA) is the interface between the marine components to Skylab
* [CRTM v3.0.0-skylabv6](https://github.com/JCSDA/crtm/wiki)
The Community Radiative Transfer Model (CRTM) is used for satellite radiance observation in Skylab. 
* [UFO v1.8](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/inside/jedi-components/ufo/index.html)
Unified Forward Operator (UFO) is used to relate the environmental observations to the model state for Skylab
* [IODA v2.7](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/inside/jedi-components/ioda/index.html)
Interface for Observation Data Access, with improved I/O performance for Skylab
* [OOPS v1.8](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/inside/jedi-components/oops/index.html)
Generic data assimilation applications that are used with all components of Skylab, including 4DEnVar with option for parallel decomposition in time.
* [SABER v1.8](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/inside/jedi-components/saber/index.html)
Background error covariances used in the Skylab data assimilation applications.
* [VADER v1.5](https://jointcenterforsatellitedataassimilation-jedi-docs.readthedocs-hosted.com/en/6.0.0/inside/jedi-components/vader/index.html)
Generic variable changes used in the interface to the atmospheric and ocean models.