Each developer will run the application locally for development, including a locally-hosted MySQL database. The team will stay synchronized by using GitHub to share application code. Any updates to database schema should be tracked and pushed to a directory in this repository (as explained below), so that other users can update the schema on their machine. We are doing this temporarily to avoid the cost of hosting a database in the cloud.

# Setup and Installation
Complete the following steps on your local machine.

## Clone the Repo
1. Go to the desired local parent directory
2. `git clone https://github.com/nathanbollig/rt-quic-db.git`

## Database Setup
1. Install MySQL Workbench 8.0 by following the instructions [here](https://dev.mysql.com/downloads/workbench/).
2. Install MySQL Community Server 8.0 by following the instructions [here](https://dev.mysql.com/downloads/mysql/).
     - If installing on Unix or macOS, the system variable `lower_case_table_names` should be set to 1 using the instructions [here](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_lower_case_table_names).
3. After installation of MySQL Community Server, configure with default settings and:
     - Use Legacy Authentication Method (Retain MySQL 5.x Compatibility)
     - Create your own root account
     - Create a DB Admin user with username 'quicdbadmin' and password 'quicdbadmin'.
4. In MySQL Workbench, create a MySQL connection to your MySQL server on localhost (if it is not available by default). Try connecting to it.
5. Run remaining database configuration steps and setup SQL queries from this [[page|Quake Database]].

## Install Python
Install Python 3.7 by following the instructions [here](https://www.python.org/downloads/). Note: Later versions of Python may work, but have not been thoroughly tested.

## Recommended: Open Project in PyCharm
You can use a different IDE, but here is what I do to open this as a project in PyCharm.

1. Install PyCharm Community Edition by following the instructions [here](https://www.jetbrains.com/pycharm/download).
2. Open the local git repo `rt-quic-db` as a project in PyCharm.
3. Create a virtual environment with Python 3.6 base interpreter and `/rt-quic-db/requirements.txt` for dependencies.
4. Wait for package installation to complete.

## Setting Environment Variables
The application reads environment variables from a file called `vars.env`, but this file is not available in the public repository because it contains authentication tokens to third-party services used by the application.

To set environment variables, obtain and place `vars.env` in the `\main` directory of the local installation.

The following variables are required:
* FLASK_KEY
* DB_USER
* DB_PASSWORD
* DB_HOST
* DB_NAME

The following are optional:
* GH_TOKEN
* REPO_NAME
* DSN
* GMAIL_USERNAME
* GMAIL_PASSWORD

Many of the application's functions will work without the optional variables, but the following functions will be affected:
* Error logging
* Account recovery via email
* Submit feedback (automatic Github issue creation)

# Getting Started

## Running the Application
1. Open the project and run `app_server.py` to start the application. Note at the bottom of this file, where the port number is specified (currently 55555).
2. Open a browser to `localhost:55555` to access the user interface.

## Creating a Research Team Admin User
Follow the instructions on this [[page|Adding Research Teams]] to create an application user, new research team, and affiliate your user with that research team in your Quake installation.

Note: Don't email the development team with your team information (Step 3 of Team Admin User Registration). Instead, perform the indicated steps to create your team, affiliate it with your user, and activate your user.

## Review System Admin Workflows
1. Navigate to the Quake [user documentation](https://nathanbollig.github.io/rt-quic-db). In the System Administration section, read about creating locations and plate templates. 
2. Create 1 location and 1 plate template for your team. (This is something a system admin would do in advance for their end users.)
3. Later, consider practicing the admin workflow of activating and setting up a new user, as described in the documentation.

## Review End User Workflows
Pretend you are a non-administrative end user, and follow the Quick Start Guide on the application home page. Assay .csv files will be available in our project Google Drive.

# Development Workflows

Make sure that, to the extent possible, you are running the most current application code and using the most current database schema in your local MySQL server. Make sure to push or submit pull requests to the correct branch in the git repo.

## Pushing Updates to Application Code
To push updates to application code (python, HTML, CSS, JavaScript), create a commit and push your changes or submit a pull request to the correct branch in this GitHub repository.

## Pushing Updates to Database Schema
The `database` folder in this repo contains the .sql files that can be used to import the database schema into a local MySQL server. Most files represent table schema only, except tables starting with "c_" (category lists) and "userroledefinitions". For these tables, the .sql files should contain schema and data.

If you update the database schema (add or edit a column, create new table, etc.), then follow the steps below to export these .sql files to the repo. These steps describe how to export all relevant tables, but you may only need to export a subset of them.

1. Move the contents of `/database` that you are going to replace to `/database/archive` in your local git repo.
2. Open MySQL Workbench, select the appropriate connection, go to Server > Data Export
3. On the left panel, select `nbollig$rt_quic_db`.
4. On the right panel, select Schema Objects except those starting with "c_" and "userroledefinitions" (all or as many that you need to update). Select "Dump Structure Only".
5. Select "Export to Dump Project Folder" and browse to a local directory on your machine. Press Start Export.
6. Repeat Step 2
7. Repeat Step 3
8. On the right panel, select Schema Objects starting with "c_" and "userroledefinitions" (any omitted in Step 4 that you need to update). Select "Dump Structure and Data".
9. Select "Export to Dump Project Folder" and browse to a different local directory on your machine. (If you select the same directory, it will overwrite it.) Press Start Export.
10. Move the .sql files created by Steps 5 and 9 to `/database` in your local git repo.
11. Check that the same number of files are present as before. You should have added the same number of files to replace those moved in Step 1.
11. Commit and push these changes or submit a pull request to update `/database` in the GitHub repository.

Please ensure the associated commit messages and/or pull request documents a clear description of the schema change you made and why.

## Pushing updates to end-user documentation
Follow the instructions [[here|Management of Project Documentation]].