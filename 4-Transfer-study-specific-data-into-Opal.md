
___
**Do not complete this section until it has been agreed which variables will be required for the research question that the consortium is addressing.**
___

# OVERVIEW

This section will explain how to prepare data and a data dictionary that will be uploaded to Opal.

The following steps will be explained:

1. Preparing a data file for the variables that are required to generate the harmonized variables
2. Preparing a data dictionary to describe the data and allow an empty table to be generated in Opal 
3. Creating a project in Opal
4. Creating an empty table in the project by uploading the data dictionary
5. Populating the empty table by uploading and importing the data file

Note that for data that is available in the SPSS format, the dictionary and data can be contained in a single file. This reduces the amount of work that needs to be done and is recommended for SPSS users.

# PREPARE DATA FILE

## STUDY SPECIFIC VARIABLES

For your study, a list of study-specific variables will be supplied to you based on the mapping protocol developed by the harmonisation working group. 

These are the variables that need to be uploaded to Opal and will need to be in your data file. The mapping protocol will then convert these study-specific variables into the harmonised variables. 

## DATA FILE TYPE

While there are more than two different types of data file types, we will only cover the two most common formats for data import:

* **CSV** is a “delimiter separated values” text file format. First row are the variable names, subsequent rows are the participant values. The first column is expected to be the **anonymous** participant identifier. **Note that this format requires a separate dictionary file to be generated (see below). InterConnect technical support can provide examples and help you generate these files**

* **SPSS** source file must be a valid non-compressed binary file with a .sav extension. In Opal an SPSS file represents a table and its variables are used as the table's data dictionary. An Opal compatible SPSS file must have its first variable represent the **anonymous** identifiers. If this is not the case, before a file import, the identifier variable must be moved to the first position of the SPSS variable sheet. If you are an SPSS user, then this method is much quicker than preparing separate data and data dictionary files.

If your data are in **SAS**, **Stata** or other format, then there are some options for reaching one of the formats above.

**Stat/Transfer** can be used to convert to **SPSS** format, but you will need to purchase a license.

Otherwise:

* **Stata** - download and run [this script](https://github.com/interconnectDiabetes/opal_file_gen) to generate the CSV file and matching data dictionary. Contact InterConnect Technical Support if more information is required.

* **SAS** - if your formats are stored as a format catalogue, then it is possible to use a ```PROC EXPORT``` statement to convert to an SPSS file with value labels etc. incorporated. Contact InterConnect Technical Support if more information is required. 

* Other data formats - please contact InterConnect Technical Support for advice.

## MANAGE DATA INCONSISTENCIES AND CREATE CLEAN DATASETS

Before creating the data file it is sensible to run diagnostic checks on the data. Otherwise, if problems are not discovered until later, then more work will have to be redone.

#### a) Run Descriptive Statistics

Data distribution and variables’ associations should be tested to ensure data quality. Data should be checked for odd distributions (e.g. 92% missing values for income), impossible ranges (e.g. sleeping more than 24 hours per day), and contradictory values (e.g. age of onset of diabetes is higher than the actual age of participant). The data should also conform to the questionnaire flow taking into consideration all skip patterns.

#### b) Manage Problematic Values and Document Decisions

Management of the problematic values is context specific. It is recommended that a local group reviews each case and recommends solution strategies. All data cleaning decisions should be transparent and well documented to be provided to the harmonization working group.

#### c) Manage Problematic Characters

It is recommended that you perform the following checks to avoid problems later in the process:

* Missing values cannot be indicated through the use of a full stop (.) as this is interpreted as a decimal value of 0.0. It is preferable to use a missing indicator such as -9999.

* Check variable names for leading or trailing spaces, and remove these. The TRIM function in Excel can be useful for this.

## CREATE DATA FILE

You will need to develop a new data file with the required variables (as detailed by the InterConnect harmonization team) and data. Here is [an example](https://github.com/interconnectDiabetes/Standard_operating_procedures/blob/master/my_table_name.csv).

**If you are creating a CSV file (not SPSS)** the first row of the table should be used for the variable names. Watch out for trailing spaces in variable names as this can cause problems later on. The naming of the data file should indicate the study and data release it belongs to so that it is possible to identify where the data was sourced from.

___

**Keep note of the name that you choose for your data file for use the next section.**

___

# PREPARE DATA DICTIONARY FILE

## OVERVIEW OF THE DATA DICTIONARY FILE

The data dictionary details information for each variable to enhance comprehension and highlight existing heterogeneity across different studies. The data dictionary can be used in Opal to generate an empty table that is populated with the data file. Without the data dictionary, when the data are uploaded they cannot be interpreted and are stored as plain text.

___

**IMPORTANT NOTE** - if you can convert your data to **SPSS** format, then it is possible to use a native SPSS file directly rather than recreating the information in Excel. If you are able to convert your data to SPSS format, then this is recommended as the upload process is simpler and you can ignore the rest of the section regarding data dictionaries.

___

## STRUCTURE OF THE DATA DICTIONARY FILE

The data dictionary information required for each study variable is presented in table 1, and an example file can be found [here](https://github.com/interconnectDiabetes/Standard_operating_procedures/blob/master/example_datadictionary.xlsx). Data dictionary information can be  updated directly in Opal or uploaded to Opal in an Excel file (recommended). **InterConnect technical support can assist with the generation of this file, for example by providing or running Stata scripts to create the file directly from Stata**

**Table 1:** Data dictionary information to be documented for each study-specific variable

| **Field** | **Definition** |
| ------------- | ------------- |
| **Table**  |  Name of the table the variable is associated with. **IDEALLY THIS SHOULD MATCH THE FILE NAME YOU CHOSE PREVIOUSLY** |
|**Variable name** | Name of the variable – watch out for leading/trailing spaces in variable names as this can cause problems later on |
|**Label** | Short description of the variable specifying its content (e.g. _Type of diabetes_) Further information can be added in the description field. 
|**Description**|Additional information about the variable such as: <ul><li> For variables collected by questionnaire, the question itself or any relevant information about the variable (e.g. _Have you ever been told by a doctor that you had diabetes?_)</li><li>For variables about physical/laboratory measures, any relevant information describing the context of measurement (e.g. _self-reported measure, measure by a trained professional_) or related to the protocol (e.g. _measure taken when the participant is at rest_)</li><li>For derived or constructed variables, any relevant information about the derivation or construction of the variable (e.g. _MMSE total score, total energy in Kcal per day derived from diet questionnaire_)</li></ul>|
|**Value type**| Type of variable:<ul><li>Decimal (_numerical values with a fractional component_)</li><li>Integer (_numerical values without a fractional component_)</li><li>Text (_alphanumerical values_)</li><li>Date (_values written in a defined date format_)</li><li>Datetime (_values written in a defined date and time format_)</li><li>Boolean (_two possible values (usually denoted true or false)_)</li></ul>|
|**Unit**|Measurement unit of the variable (e.g. _cm, mmol/L_)|

| |**Additional information for categories (separate tab in Excel file)** |
| ------------- | ------------- |
|*Category code*	|Value assigned to  each  variable  category  (e.g.  Type  of  diabetes  has  5 categories: _1, 2, 3, 8, 9_)|
|*Category label*|Short description of the category (e.g.: <ul><li>1: _Type 1 diabetes_ </li><li>2: _Type 2 diabetes_</li><li>3: _Gestational diabetes_</li><li>8: _Prefers not to answer_</li><li>9: _Missing_</li></ul>|
|*Missing*|Code assigned to each category identifying it as a missing value (e.g.:<ul><li>1: _Type 1 diabetes (Not missing = 0)_</li><li>2: _Type 2 diabetes (Not missing = 0)_</li><li>3: _Gestational diabetes (Not missing = 0)_</li><li>8: _Prefers not to answer (Missing = 1)_</li><li>9: _Missing (Missing = 1))_</li></ul>|

# CREATE NEW PROJECT

In Opal, a project is the workspace for managing tables of data. Opal can support several projects and each project can have many tables. It is required to create a project before importing data into Opal.

1. Go to the "Projects" page.
2. Add a Project by clicking on the "Add Project" button. Then, in the "Add Project" popup window,

   a. Enter a suitable name in the name field (e.g. XYZ_DIAB_CHILD for a project for study XYZ that will investigate diabetes in children),

   b. Select the database you created in section 2 as the project’s data store,

   c. Save the project.

# CREATING A TABLE AND UPLOADING DATA IN OPAL

## CREATING AN EMPTY TABLE USING A DATA DICTIONARY IN OPAL

An empty table can be created from the data dictionary Excel file. **This section can be skipped if you are using an SPSS file.** Below are the steps:

|||
|---|---|
|1. Go to the project page that you created previously||
|2. Click the Add Table button and choose “Add/update tables from dictionary…”|![pic](https://cloud.githubusercontent.com/assets/8521654/19808975/10acd500-9d1f-11e6-9d6b-d4c8f05ff143.png)|
|3. Click on “Browse”, make sure you are in your user's home folder and select “Upload” |![pic](https://cloud.githubusercontent.com/assets/8521654/19809041/55df4662-9d1f-11e6-803c-b317789942f0.png)|
|4. Upload your data dictionary,|![pic](https://cloud.githubusercontent.com/assets/8521654/19809067/748847b2-9d1f-11e6-82af-9c4198f2cd98.png)|
|5. Select the uploaded file by checking the box. Click “Select” and then “Next >”,|![pic](https://cloud.githubusercontent.com/assets/8521654/19809091/8d7c3756-9d1f-11e6-8f76-8914c0a83787.png)|
|6. Check the box next to your table name (there should be only new variables),|![pic](https://cloud.githubusercontent.com/assets/8521654/19809501/7dfb7786-9d21-11e6-93da-b8238dab7592.png)|
|7. Click “Finish”. You should see an empty table in your project.|![pic](https://cloud.githubusercontent.com/assets/8521654/19809522/9449c5a6-9d21-11e6-9628-fb4b4ebfa353.png)|

## UPLOADING DATA TO YOUR NEW TABLE IN OPAL

After creating the empty table, it needs to be populated with your data. Depending on whether you are using a CSV (Excel) file or SPSS file, the steps are slightly different.

### For a CSV file (can be created with Excel):

|||
|---|---|
|1. Go to the project page that you created previously – you should see an empty table,|![pic](https://cloud.githubusercontent.com/assets/8521654/19809749/853729e0-9d22-11e6-9d2f-509236c2f0cb.png)|
|2. Click on the "Import" button to open the "Import Data" window,|![4-5-2-2](https://cloud.githubusercontent.com/assets/8521654/19810351/053b5bbe-9d25-11e6-9201-04f54d6e548a.png)|
|3. Click “Next” and then “Browse”,|![4-5-2-3](https://cloud.githubusercontent.com/assets/8521654/19810353/053d33c6-9d25-11e6-970c-470ec9db16a3.png)|
|4. Select “Upload” to upload your data file (CSV format),|![4-5-2-4](https://cloud.githubusercontent.com/assets/8521654/19810352/053b37b0-9d25-11e6-858d-be2b94ad7ceb.png)|
|5. Select the uploaded file, click “Select” and then “Next”,|![4-5-2-5](https://cloud.githubusercontent.com/assets/8521654/19810349/053a578c-9d25-11e6-9efe-10de67af1d13.png)|
|6. **VERY IMPORTANT**  – check that the name in the “Destination Table” field matches the name of your table that you created previously.*<br>If in doubt, delete the contents of the field and then start to type your table name<br>– an autocomplete option should appear.|![4-5-2-6](https://cloud.githubusercontent.com/assets/8521654/19810350/053a5ad4-9d25-11e6-8896-f74f6f7bf0fa.png)|
|7. Click “Next”. If the data look reasonable, then click “Next” again,|![4-5-2-7](https://cloud.githubusercontent.com/assets/8521654/19810348/0534621e-9d25-11e6-855d-3888cd1fdc40.png)|
|8. Check the box next to your table name.<br>Confirm that there are no new, modified or conflicting variables and click “Next”.<br>If this is not the case, go back and check your table name in step #6,|![4-5-2-8](https://cloud.githubusercontent.com/assets/8521654/19810354/054a6e42-9d25-11e6-8c75-ee20f8151a01.png)|
|9. Click “Finish”.<br>Your table should now be populated with the data.<br>This may take a while, but if you refresh the page the number of entities should start to increase.|![4-5-2-9](https://cloud.githubusercontent.com/assets/8521654/19810346/051f3164-9d25-11e6-87e3-0670b3766113.png)|

*If this step is not done correctly, the data will not be inserted into your empty table. Instead a new table will be created that just contains text values.

### For a SPSS file, the process is almost identical to the CSV file but does not require the data dictionary step:

|||
|---|---|
|1. Go to the project page that you created previously,|![4-5-3-01](https://cloud.githubusercontent.com/assets/8521654/19857886/53348a6c-9f77-11e6-83c9-d4cfabd9a190.PNG)|
|2. Click on the "Import" button to open the "Import Data" window,|![4-5-3-02](https://cloud.githubusercontent.com/assets/8521654/19857888/5350d852-9f77-11e6-94af-6a4060f200d3.PNG)|
|3. For the "Data Format" drop-down, select "SPSS" option and click on the "Next" button.|![4-5-3-03](https://cloud.githubusercontent.com/assets/8521654/19857889/53557bbe-9f77-11e6-80a2-feb800c8119d.PNG)|
|4. Click "Browse", navigate to your user's home folder and select “Upload” to upload your data file,|![4-5-3-04](https://cloud.githubusercontent.com/assets/8521654/19857891/5359492e-9f77-11e6-90b2-6a8cadb5a366.PNG)|
|5. Select the uploaded file, click “Select” and then “Next”,|![4-5-3-05](https://cloud.githubusercontent.com/assets/8521654/19857890/5355eb1c-9f77-11e6-9d56-60fe060f524c.PNG)|
|6. Click on the "Next" button so that you skip the "Import Data" step (no need to enter a table name).|![4-5-3-06](https://cloud.githubusercontent.com/assets/8521654/19857892/535da6fe-9f77-11e6-829d-770ff2230b89.PNG)|
|7. Tick the checkbox to the left of your table and click on the "Next" button.|![4-5-3-07](https://cloud.githubusercontent.com/assets/8521654/19857887/534edbce-9f77-11e6-828f-2f61f97141fc.PNG)|
|8. Click on the "Next" button.|![4-5-3-08](https://cloud.githubusercontent.com/assets/8521654/19857894/53617f40-9f77-11e6-8624-adce2d164f2a.PNG)|
|9. Click on the "Finish" button.|![4-5-3-09](https://cloud.githubusercontent.com/assets/8521654/19857893/536030fe-9f77-11e6-92a2-77523711f6a3.PNG)|