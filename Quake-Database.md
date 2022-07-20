This page describes the database structure, common data, and configuration instructions for a new Quake environment. 

# Overview of Database Structure and Common Data
## Schema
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

# Database Setup

## Installation
Install MySQL Community Server 8.0 by following the instructions [here](https://dev.mysql.com/downloads/mysql/).

## Configuration
1. After installation of MySQL Community Server, configure with default settings and:
     - Use Legacy Authentication Method (Retain MySQL 5.x Compatibility)
     - Create a root account
     - Create a DB Admin user with username 'quicdbadmin' and password 'quicdbadmin'.
2. In MySQL Workbench, create a MySQL connection to the MySQL server using root account.
3. Run the query: ```CREATE SCHEMA `nbollig$rt_quic_db`;```
4. Go to Server > Data Import.
5. In the "Import from Dump Project Folder", navigate to `/database` in the git repo.
6. Select the `nbollig$rt_quic_db` schema to import, and on the right make sure that all available Schema Objects are selected. Press Start Import.
7. Right-click `nbollig$rt_quic_db` and Set as Default Schema.

## Setup SQL Queries
Run the following queries once in a fresh database.
* ```Insert into team (team_ID, name) values (1, '...Create New Team...');```
* `SET GLOBAL local_infile = true;`