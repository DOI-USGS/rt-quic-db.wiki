This page describes the database structure, common data, and configuration instructions for a new Quake environment. 

# Overview of Database Structure and Common Data
## Schema
[under construction]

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
2. In MySQL Workbench, create a MySQL connection to the MySQL server.
3. Run the query: ```CREATE SCHEMA `nbollig$rt_quic_db`;```
4. Go to Server > Data Import.
5. In the "Import from Dump Project Folder", navigate to `/database` in the git repo.
6. Select the `nbollig$rt_quic_db` schema to import, and on the right make sure that all available Schema Objects are selected. Press Start Import.

## Setup SQL Queries
Run the following queries once in a fresh database.
* ```Insert into team (team_ID, name) values (1, 'Create New Team');```
* `SET GLOBAL local_infile = true;`

# Connecting App to Database
[under construction]