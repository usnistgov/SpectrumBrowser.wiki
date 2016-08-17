The purpose of this project is to provide a server infrastructure and visualization tools for a collection of sensors that report RF Power spectrum measurements at different locations. This project provides the following:

- A data specification for interaction between sensors and server. 
- A server infrastructure that gathers the data sent by sensors, puts the reported data in a database.
- A REST based query facility that can answer questions about spectrum power measurements and occupancy for a given sensor, at a given location, for a given frequency band and for a given time range.
- An Administrator portal that allows administrators to configure the system and sensors managed by the system.
- Visualization facilities that allow the user to analyse spectrum data for a given sensor and frequency band.

In essence, this project provides a sensor management cloud with sensor specific visualization and query facilities.