Each developer will run the application locally for development, including a locally-hosted MySQL database. The team will stay synchronized by using GitHub to share application code. Any updates to database schema should be tracked and pushed to a directory in this repository (as explained [[here|Development Workflows]]), so that other users can update the schema on their machine. We are doing this temporarily to avoid the cost of hosting a database in the cloud.

The general installation steps are detailed below. If installing on a Linux platform, these [[notes|Linux Installation Notes]] may also be helpful.

# Database Setup
### MySQL Installation
1. Install MySQL Workbench 8.0 by following the instructions [here](https://dev.mysql.com/downloads/workbench/).
2. Install MySQL Community Server 8.0 by following the instructions [here](https://dev.mysql.com/downloads/mysql/).
     - If installing on Unix or macOS, the system variable `lower_case_table_names` should be set to 1 using the instructions [here](https://dev.mysql.com/doc/refman/8.0/en/server-system-variables.html#sysvar_lower_case_table_names).
3. During installation of MySQL Community Server, configure with default settings and:
     - Use Legacy Authentication Method (Retain MySQL 5.x Compatibility)
     - Create your own root account
     - *Create a DB Admin user - Use a username and password that you keep private
4. Run Configuration Steps in MySQL Workbench and Setup SQL Queries below.

*Can also do this step after installation, e.g. in MySQL Workbench.

### Configuration Steps in MySQL Workbench
1. Create a MySQL connection to your MySQL server on localhost (if it is not available by default). Connect to it.
2. Run the query: ```CREATE SCHEMA `nbollig$rt_quic_db`;```
3. Go to Server > Data Import.
4. In the "Import from Dump Project Folder", navigate to `/database` in the git repo.
5. Select the `nbollig$rt_quic_db` schema to import, and on the right make sure that all available Schema Objects are selected. Press Start Import.
6. Right-click `nbollig$rt_quic_db` and Set as Default Schema.

### Setup SQL Queries
Run the following queries once in a fresh database.
* ```Insert into team (team_ID, name) values (1, '...Create New Team...');```
* `SET GLOBAL local_infile = true;`

# Files Setup
### Clone the Repo
1. Go to your desired local main project directory
2. `git clone https://github.com/DOI-USGS/rt-quic-db.git`

### Setting Environment Variables
The application reads environment variables from a file called `vars.env`, but this file is not available in the public repository because it contains authentication tokens to third-party services used by the application.

To set environment variables, obtain and place `vars.env` in the main directory of the local installation.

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

# Python Setup
### Install Python
Install Python 3.7 by following the instructions [here](https://www.python.org/downloads/). Note: Later versions of Python may work, but have not been thoroughly tested.

### Recommended: Open Project in PyCharm
You can use a different IDE, but here is what I do to open this as a project in PyCharm.

1. Install PyCharm Community Edition by following the instructions [here](https://www.jetbrains.com/pycharm/download).
2. Open the local git repo `rt-quic-db` as a project in PyCharm.
3. Create a virtual environment with Python 3.7 base interpreter and `/rt-quic-db/requirements.txt` for dependencies.
4. Wait for package installation to complete.

# Application Setup
### Running the Application
1. Run `app_server.py` to start the application. Note at the bottom of this file, where the port number is specified (currently 55555).
2. Using a browser, connect to `localhost:55555` to access the user interface.

### Creating a Research Team Admin User
Follow the instructions on this [[page|Adding Research Teams]] to create an application user, new research team, and affiliate your user with that research team in your Quake installation.

Note: Don't email the development team with your team information (Step 3 of Team Admin User Registration). Instead, perform the indicated steps to create your team, affiliate it with your user, and activate your user.