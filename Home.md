## Tableau Definition Import Utility wiki

### Usage
To get started, you will need to download the source and compile it or you can download the zipped binary from the binaries folder.

You will also need to have a Tableau workbook (.twb file) that has one or more data sources in it that you want to add the tooltip text to.

A flat file containing your definitions will need to be created as well. If your column definitions are stored in the database, a simple SQL statement can be used to extract the column name and the related definition that is stored within the data dictionary.  This can be done in Oracle, SQL Server, etc. 

The file needs to have two columns.  It does not need to have a header row.  There will be two columns, the first should contain the column name enclosed by a character such as brackets (i.e. [COLUMN_NAME]).  The second column should be separated by a delimiter such as a comma and should contain the definition also enclosed by a character such as brackets (i.e. [This is the column_name definition text]).  Note: the enclosing character and delimiters are limited to a single character. 

Example of a definition file below
![Definition File Example](https://raw.githubusercontent.com/beckerben/TableauDefinitionImportUtility/master/Misc/Images/DefinitionsFile.png)

