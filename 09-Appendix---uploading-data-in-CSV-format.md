
### The remaining sections are not relevant if you have uploaded your data in SAS, SPSS or Stata format!



# For CSV files only - prepare data dictionary file

## Overview of the data dictionary file

The data dictionary details information for each variable to enhance comprehension and highlight existing heterogeneity across different studies. The data dictionary can be used in Opal to generate an empty table that is populated with the data file. Without the data dictionary, when the data are uploaded they cannot be interpreted and are stored as plain text.

___

**IMPORTANT NOTE** - the data dictionary is only applicable if you cannot convert your data to SPSS, SAS or Stata format

___

## Structure of the data dictionary file

The data dictionary information required for each study variable is presented in table 1, and an example file can be found [here](https://github.com/interconnectDiabetes/Standard_operating_procedures/blob/master/example_datadictionary.xlsx). Data dictionary information can be  updated directly in Opal or uploaded to Opal in an Excel file (recommended). **InterConnect technical support can assist with the generation of this file**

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

# For CSV files only - creating a table and uploading data in Opal

___

**IMPORTANT NOTE** - this section is only applicable if you cannot convert your data to SPSS, SAS or Stata format

___

## Creating an empty table using a data dictionary

An empty table can be created from the data dictionary Excel file. Below are the steps:

|||
|---|---|
|1. Go to the project page that you created previously||
|2. Click the Add Table button and choose “Add/update tables from dictionary…”|![pic](https://cloud.githubusercontent.com/assets/8521654/19808975/10acd500-9d1f-11e6-9d6b-d4c8f05ff143.png)|
|3. Click on “Browse”, make sure you are in your user's home folder and select “Upload” |![pic](https://cloud.githubusercontent.com/assets/8521654/19809041/55df4662-9d1f-11e6-803c-b317789942f0.png)|
|4. Upload your data dictionary,|![pic](https://cloud.githubusercontent.com/assets/8521654/19809067/748847b2-9d1f-11e6-82af-9c4198f2cd98.png)|
|5. Select the uploaded file by checking the box. Click “Select” and then “Next >”,|![pic](https://cloud.githubusercontent.com/assets/8521654/19809091/8d7c3756-9d1f-11e6-8f76-8914c0a83787.png)|
|6. Check the box next to your table name (there should be only new variables),|![pic](https://cloud.githubusercontent.com/assets/8521654/19809501/7dfb7786-9d21-11e6-93da-b8238dab7592.png)|
|7. Click “Finish”. You should see an empty table in your project.|![pic](https://cloud.githubusercontent.com/assets/8521654/19809522/9449c5a6-9d21-11e6-9628-fb4b4ebfa353.png)|

## Uploading data to you new table in Opal

After creating the empty table, using the dictionary, it needs to be populated with your data.

___

**IMPORTANT NOTE** - this section is only applicable if you cannot convert your data to SPSS, SAS or Stata format

___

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