# Seismology Roadmap
In order to provide useful earthquake alerts, an Earthquake Early Warning (EEW) system has to recognize hazardous earthquakes quickly and reliably. The speed of the alert, that is, the time elapsed between the origin of an earthquake and the delivery of the alert to a user, determines the time available for the user to take protective action. The alert reliability is necessary for ensuring that the system issues alerts for all strong earthquakes and does not issue alerts for small earthquakes or no earthquakes at all.
The main role of seismology in an EEW system is to receive signals recorded by the seismic network, recognize earthquakes and evaluate their magnitude and location. Based on the earthquake characterization, the system then evaluates the hazard and issues alerts in a region, where strong shaking is expected.
This is a short overview of the roadmap for the development of the seismological apparatus for OpenEEW. The individual system components are also listed and described in Projects: Seismology Roadmap and Issues, where we will track the progress of the system development.

## The algorithm components
The seismological apparatus for recognition and characterization of earthquakes will comprises five major components:
* Earthquake detection: An algorithm that detects significant (earthquake) shaking at individual seismic stations and determines the time of the shaking arrival to the station.
* Event association: An algorithm that collects shaking detections from individual stations and evaluates whether the shaking has a common cause in an earthquake.
* Magnitude determination: If an earthquake is detected, the algorithm determines its magnitude. 
* Location determination: If an earthquake is detected, the algorithm determines location of its epicenter/hypocenter.
* Shaking intensity estimation: Based on the distance to the earthquake epicenter, the algorithm estimates the shaking intensity at the user's location.


![seismology_roadmap_v1_edge](https://user-images.githubusercontent.com/37088604/95056878-a3375a00-06f5-11eb-8a80-d74f0dd0d0b6.png)