 
# How to import samples

## Sample file csv layout

An example file is located [here](files/spherical_sampled.csv).  It consists 
of 5 columns.  Columns `x1` through `x4` are the input columns and 
column `y` is the value returned from the 4D spherical function.

In general the csv file must contain a single header row with the names of
the input parameters and all outputs.  Each run of the model/function is a
row in the file.  All inputs and outputs must be scalar values.

## Instructions

These instructions reference the csv file located
[here](files/spherical_sampled.csv).  This
file contains 120 samples of the 4D spherical function.  The inputs are
labeled `x1` through `x4` and the function value is in the column `y`.

1. Click on the 'New Project' button in the project browser
   ![](images/new_project_selection.png)
2. Fill out the dialog box as shown.  It is important that the input names
   and ranges match those in the csv file.
   ![](images/spherical_function_info.png)
3. Click the next button.
   ![](images/spherical_project_info_next.png)
4. Click the import button on the select samples dialog.
   Click "Browse..." which will open a file dialog.  Select the csv file
   you want to import.  This will show a scatterplot matrix preview of the
   data.
   ![](images/spherical_project_import.png)
6. Click the "Run" button which will build the GP model.
   ![](images/spherical_gp_building.png)
7. Once the GP model is done building the response selector dialog will
   appear.  There is an option for each output, whether you want to minimize,
   maximize or ignore it.  For the spherical function we want to minimize it.
   Then click the "Ok" button which will open the main Tuner project window.
   ![](images/spherical_project_response.png)
8. By default, no response is selected.  To select the response, click 
   the controls tab.  Then in the "Response 1" combo box, select "y" as
   the output.  
   ![](images/spherical_project_hs.png)
   This will activate the hyperslice matrix.

