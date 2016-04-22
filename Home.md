## Tableau Definition Import Utility wiki

To get started, you will need to download the source and compile it or you can download the zipped binary from the [binaries folder](https://github.com/beckerben/TableauDefinitionImportUtility/tree/master/Binaries).

You will also need to have a Tableau workbook (.twb file) that has one or more data sources in it that you want to add the tooltip text to.

A flat file containing your definitions will need to be created as well. If your column definitions are stored in the database, a simple SQL statement can be used to extract the column name and the related definition that is stored within the data dictionary.  This can be done in Oracle, SQL Server, etc. 

The file needs to have two columns.  It does not need to have a header row.  There will be two columns, the first should contain the column name enclosed by a character such as brackets (i.e. [COLUMN_NAME]).  The second column should be separated by a delimiter such as a comma and should contain the definition also enclosed by a character such as brackets (i.e. [This is the column_name definition text]).  Note: the enclosing character and delimiters are limited to a single character. 

Example of a definition file below
![Definition File Example](https://raw.githubusercontent.com/beckerben/TableauDefinitionImportUtility/master/Misc/Images/DefinitionsFile.png)

Now that you have your file and inputs, you can launch the application exe.  
![Tableau Definition Import Utility]
(https://raw.githubusercontent.com/beckerben/TableauDefinitionImportUtility/master/Misc/Images/Application.png)

The utility is self explanatory for the most part.  Simply browse to your files, verify the delimiters used for the column separator and enclosure and choose whether to overwrite existing tooltip text that may already exist in the Tableau workbook with what is in the definition file.  Click the "Import" button and the help text will be merged matching on the column name stored within the Tableau workbook.  Note: The match is not on the friendly name but on the actual database column name.  It is not case sensitive so no need to worry about the case used within the definition CSV file.  A loose match is also made where the same column name may exist but Tableau aliases it with parenthesis to separate distinguish it. This happens with PK / FK where the same "ID" field name exist in a parent and child table, the utility will account for that and recognize these as the same column.

The original Tableau workbook file is left as is and a new Tableau workbook is created in the same directory as the original workbook with a suffix of ".imported".  To view it, simply rename it and open it within Tableau.

The following image shows an example of the XML blocks that contain the actual tooltip text within the Tableau workbook:
![Tableau Tooltip XML](https://raw.githubusercontent.com/beckerben/TableauDefinitionImportUtility/master/Misc/Images/TableauXML.png)

If you have questions or issues, feel free to log an issue in the issue log within github.  Hopefully this utility is useful to others!