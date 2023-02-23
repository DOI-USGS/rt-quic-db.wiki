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
Follow the instructions [[here|End-User Documentation]].

## Creating new release
Tasks related to creating a new release:
* Update release number in metadata file `code.json`
* Update the release number in end-user documentation