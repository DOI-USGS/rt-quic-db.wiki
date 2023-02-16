# Overview of Quake
## Database Schema
Quake is built on top of a MySQL database. The output of the RT-QuIC instrument is represented as an `assay`, which includes a set of wells. Wells of a given assay are represented by `well_condition` records. There is a time series of fluorescence values (an `observation` record at each time point) associated with each well. Certain metadata, `location`, and `plate` (plate template) records are logically associated with the assay. Other metadata are associated with the well, including `sample` records that represent the sample placed into a given well.

An organization in Quake is represented as a `Team`. Users (`users`) are affiliated with a team via `teamaffiliatedwithuser`. Locations, plate templates, samples, and assays are team-specific. Users are granted security points via `usersecurity`. 

See this [page](https://nathanbollig.github.io/rt-quic-db/_build/html/definitions.html) of end-user documentation for further definitions of the entity names.

The following diagram summarizes the database schema:

[[https://github.com/nathanbollig/rt-quic-db/blob/master/docs/photos/schema_2-10-22.png]]

## Common Data
A fresh database needs to be populated with certain data that is common/shared across all new installations. This common data includes the following:
   - `c_security_points`: rows represent security points
   - `c_species`: rows correspond to the options in species category lists in Quake
   - `c_user_roles`: rows represent user roles
   - `c_usstates`: rows correspond to the options in US State category lists in Quake
   - `userroledefinitions`: rows represent associations of security points with user roles

# Getting Started

### Installation
[[Install Quake|Installation]]

### Running the Application
1. Run `app_server.py` to start the application. Note at the bottom of this file, where the port number is specified (currently 55555).
2. Using a browser, connect to `localhost:55555` to access the user interface.

### Review System Admin Workflows
1. Navigate to the Quake [user documentation](https://nathanbollig.github.io/rt-quic-db). In the System Administration section, read about creating locations and plate templates. 
2. Create 1 location and 1 plate template for your team. (This is something a system admin would do in advance for their end users.)
3. Later, consider practicing the admin workflow of activating and setting up a new user, as described in the documentation.

### Review End User Workflows
Pretend you are a non-administrative end user, and follow the Quick Start Guide on the application home page. Assay .csv files will be available in our project Google Drive.