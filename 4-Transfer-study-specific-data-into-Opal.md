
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

* **CSV** is a “delimiter separated values” text file format. First row are the variable names, subsequent rows are the participant values. The first column is expected to be the **anonymous** participant identifier. **InterConnect technical support will  provide an EXAMPLE data file for your study to show what the structure looks like. It is important that you check the information in the file is correct or the variables will not be generated correctly.**

* **SPSS** source file must be a valid non-compressed binary file with a .sav extension. In Opal an SPSS file represents a table and its variables are used as the table's data dictionary. An Opal compatible SPSS file must have its first variable represent the **anonymous** identifiers. If this is not the case, before a file import, the identifier variable must be moved to the first position of the SPSS variable sheet. If you are an SPSS user, then this method is much quicker than preparing separate data and data dictionary files.

For more information about the available file based formats, see [Opal Datasource Types](http://wiki.obiba.org/display/OPALDOC/Datasource+Types) documentation.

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

You will need to develop a new data file with the required variables (as detailed by the InterConnect harmonization team) and data. The first row of the table should be used for the variable names. Watch out for trailing spaces in variable names as this can cause problems later on. The naming of the data file should indicate the study and data release it belongs to so that it is possible to identify where the data was sourced from.

___

**Keep note of the name that you choose for your data file for use the next section.**

___

# PREPARE DATA DICTIONARY FILE

## OVERVIEW OF THE DATA DICTIONARY FILE

The data dictionary details information for each variable to enhance comprehension and highlight existing heterogeneity across different studies. The data dictionary can be used in Opal to generate an empty table that is populated with the data file. Without the data dictionary, when the data are uploaded they cannot be interpreted and are stored as plain text.

___

Note that if you prefer to work in SPSS, then it is possible to use a native SPSS file directly rather than recreating the information in Excel.

___

## STRUCTURE OF THE DATA DICTIONARY FILE

The data dictionary information required for each study variable is presented in table 1. Data dictionary information can be  updated directly in Opal or uploaded to Opal in an Excel file (recommended). **InterConnect technical support will supply you with a DRAFT data dictionary Excel file for your study as a starting point to show what the structure looks like. It is important that you check the information in the file is correct or the variables will not be generated correctly.**

**Table 1:** Data dictionary information to be documented for each study-specific variable

| **Field** | **Definition** |
| ------------- | ------------- |
| **Table**  |  Name of the table the variable is associated with. **IDEALLY THIS SHOULD MATCH THE FILE NAME YOU CHOSE PREVIOUSLY** |
|**Variable name** | Name of the variable – watch out for leading/trailing spaces in variable names as this can cause problems later on |
|**Label** | Short description of the variable specifying its content (e.g. _Type of diabetes_) Further information can be added in the description field. 
|**Description**|Additional information about the variable such as: <ul><li> For variables collected by questionnaire, the question itself or any relevant information about the variable (e.g. _Have you ever been told by a doctor that you had diabetes?_)</li><li>For variables about physical/laboratory measures, any relevant information describing the context of measurement (e.g. _self-reported measure, measure by a trained professional_) or related to the protocol (e.g. _measure taken when the participant is at rest_)</li><li>For derived or constructed variables, any relevant information about the derivation or construction of the variable (e.g. _MMSE total score, total energy in Kcal per day derived from diet questionnaire_)</li></ul>|
|**Value type**| Type of variable:<ul><li>Decimal (_numerical values with a fractional component_)</li><li>Integer (_numerical values without a fractional component_)</li><li>Text (_alphanumerical values_)</li><li>Date (_values written in a defined date format_)</li><li>Datetime (_values written in a defined date and time format_)</li><li>Boolean (_two possible values (usually denoted true or false)_)</li></ul>|
|**Unit**|Measurement unit of the variable (e.g. _cm, mmol/L_)|

| **Additional information for categories (separate tab in Excel file)** ||
| ------------- | ------------- |
|Category code	|Value assigned to  each  variable  category  (e.g.  Type  of  diabetes  has  5 categories: _1, 2, 3, 8, 9_)|
|Category label	|Short description of the category (e.g.: <ul><li>1: _Type 1 diabetes_ </li><li>2: _Type 2 diabetes_</li><li>3: _Gestational diabetes_</li><li>8: _Prefers not to answer_</li><li>9: _Missing_</li></ul>|
|Missing|Code assigned to each category identifying it as a missing value (e.g.:<ul><li>1: _Type 1 diabetes (Not missing = 0)_</li><li>2: _Type 2 diabetes (Not missing = 0)_</li><li>3: _Gestational diabetes (Not missing = 0)_</li><li>8: _Prefers not to answer (Missing = 1)_</li><li>9: _Missing (Missing = 1))_</li></ul>|

