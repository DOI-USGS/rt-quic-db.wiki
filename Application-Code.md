Place for notes about application code.

## Well Edit

There are two application routes (`/fillWellEdit` and `submitWellEdits`) that rely on the `ManageWC` class from `model.py`. Below is a summary of several of the methods available in the `ManageWC` class:

 1. `get_well_data`: Obtains well data for a given list of Well Condition IDs, and returns a `well_summary` dictionary like

     dict['wc_ID'] = list of wc_IDs
     
     dict['field name'] = (`agreement`, `field value`, `'wc' or 'assay' or 'both'`)

       * `agreement` is a boolean flag that is True if and only if the list of wells agree in the indicated field
       * `field value` is the actual value of the indicated field, only specified if all wells agree
       * `'wc' or 'assay' or 'both'` indicates a lookup location. Some fields appear in both the Well Condition record and the Assay record, and this indicates the lookup location for the value in this field. This is only specified if all wells agree. The value of 'both' indicates that all fields agree but they have values coming from both lookup locations.

     The `well_summary` dictionary can be used to populate the Well Edit form in the desired way. Notably, the user can select one or more wells to edit. When the Well Edit form is opened for the selected wells, the fields are only populated if all selected wells agree. The case of conflicting values is distinguished from missing values using the boolean flag. The lookup location is not used for displaying information in the Well Edit form, but is used when saving data.

     In this method, a `well_data` dictionary is constructed as a first step to creating `well_summary`. This dictionary is indexed by well condition ID. These are reindexed by field name into the `well_summary` dictionary.

 2. `save_well_data`: Takes in a dictionary of the form of `well_summary` as explained above. Creates a CSV file representing all of the values to set for each Well Condition record, following this special logic:
      * Fields not specified in the input data are kept unchanged (not affected by this save operation).
      * If a field is not populated at well level, only set it if it represents a change from what is specified at the assay level, or is required by the database.

     The CSV file is saved as a temporary file in the application working directory, then sent as an argument to the `load_well_updates` method of `WCDao`, which runs a SQL query to update the Well Condition table based on the items listed in the CSV file.
