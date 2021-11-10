Welcome to the com.castsoftware.labs.dotnet.missingtable wiki!

>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST Labs Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

***

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#aipcompatibility)
- [Supported DBMS servers](#supporteddbms)
- [Configuration instructions](#configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#analysis)
   - [Checks to be performed upon analysis](#checks)
- [What results can you expect?](#expect)
   - [List of custom objects](#objects)
   - [List of links between custom objects](#links)
   - [Sample graphical view in Enlighten](#graphical)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#limitations)
- [Release Notes](#rn)

<a name="introduction"></a>
# Introduction 
This is an extension for finding ables used in the .NET Application for which DDL is missing.
This extension generates report and also Unknown DB Objects in KB.

This extension has dependency to JEE Missing Table extension.

<a name="situation"></a>
# In what situation should you install this extension?
If your application is .NET application accessing DB, use this extension to identify tables for which DDL's are missing.

Use Cases of Extension:
- 
During the initial analysis iteration in order to help detect incomplete database code delivery. Once identified by the extension, the missing db objects are supposed to be replaced with the actual database artifacts by completing the DB code delivery and then rerunning the analysis.

1)	It increases the quality of the analysis and reduce the risk the analysis is incomplete.

<a name="aipcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with all AIP versions from 8.3.0, and will be also in future versions.
It has been tested with:    
- CAST AIP 8.3.32  

<a name="supporteddbms"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS3 | CSS4 | PG on Linux|
| -----------------------|:----:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="operation"></a>
# Operation instructions

* Download the extension from CAST Extension Downloader
  * The CAST Extension Downloader is provided along with the CAST Installation
* Install with CAST Server Manager
  * Installing an extension with new CAST Schemas
    * Launch CAST Server Manager from windows start menu and connect to the CAST Storage Service or commercial RDBMS that   is hosting your existing CAST schemas.
    * Click Schema Installation or Database Installation on the toolbar
    * Select either Application Analytics platform installation or Additional Analysis platform as per your requirements, then click Next.
    * If you have downloaded any extensions with the CAST Extension Downloader (i.e. you have extensions located in %PROGRAMDATA%\CAST\CAST\Extensions), you will see Select Extension to Install view
    * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
    * Once extension is selected for installation, click the Next button to continue.
    * The CAST schema installation options will now be displayed.
    * Click to Proceed to start the installation.
    * On completion of the CAST schema installation process, your chosen extensions will also have been installed
* Installing an extension with existing CAST schemas
  * Launch CAST Server Manager from the Windows Start menu and connect to the CAST Storage Service or commercial RDBMS that is hosting your existing CAST schemas.
  * Existing CAST schemas are listed in the CAST Server Manager window - if they have been installed as a "combined" installation (i.e. all at the same time) then they will be grouped together. Schemas that have been installed separately, will be listed separately.
  * You must install the extensions to all the schemas used by your target Application
Simply right click the "combined group" schema and then select Manage Extensions, you will see Select Extension to Install view
  * You now need to choose the Version you would like to install with CAST Server Manager. To do so use the drop down list in the Version column
  * Once extension is selected for installation, click the Next button to continue
  * The CAST schema installation options will now be displayed
  * Click to Proceed to start the installation
  * On completion of the CAST schema installation process, your chosen extensions will also have been installed


<a name="preparation"></a>
## Source preparation and analysis configuration instructions
NA

<a name="analysis"></a>
## Analysis processing

Analyze your delivered application source code in the CAST Management Studio.

## Checks to be performed upon analysis

Once the Extension has been used in the CAST AIP analysis/snapshot process, this sections describes the typical outputs, results that can be expected, depending on the extension type. It present, the typical outputs, objects and links in case of extension of technology coverage that can be displayed in CAST Enlighten


<a name="expect"></a>
## What results can you expect?
End application run:
![ENDAPP](https://github.com/CAST-Extend/com.castsoftware.uc.checkanalysiscompleteness/blob/master/report.png)

A report is created in CAST LISA folder with name "Missing_Tables_DOTNET%Y%m%d_%H%M%S.csv".

![SampleReport](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.missingtable/blob/master/Report_Sample.png)

This will have list of CS files and the referred Tables for which DDL is not delivered.

After analysis, "Missing_Tables_DOTNET%Y%m%d_%H%M%S.csv" file will available in execute tab in CMS.

Report consists of following columns:
1. .NET Source file Name
2. Table Name
3. Operation(SELECT/DELETE/UPDATE/INSERT)

## List of custom objects
| ID          | Custom object type    | 
| ------------|----------------------|
|2014000|UnknownTable|Missing Table|
|2014001|UnknownColumn|Missing Column|
|2014002|UnknownProcedure|Missing Procedure|
|2014003|UnknownFunction|Missing Function|

## List of links between custom objects
| link type| Caller type     | Callee type     | Detection pattern (as of v1.1.0)    | 
| ----------------|:----------------|:----------------|:----------------------------------------------------------------|
|useSelectLink  |DOTNET Method|	Missing Table|	
|useInsertLink  |DOTNET Method|	Missing Table|	
|useUpdateLink  |DOTNET Method|	Missing Table|	
|useDeleteLink  |DOTNET Method|	Missing Table|	
|callLink	|DOTNET Method|	Missing Table|		
|useLink        |DOTNET Method|	Missing Table|	




<a name="graphical"></a>
## Sample graphical view in Enlighten
![LinktoUnknownDBObject](https://github.com/CAST-Extend/com.castsoftware.labs.cobol.missingtable/blob/master/Cobol_To_UnknownDB_Object.JPG)

<a name="rules"></a>
## List of quality rules
none


<a name="knownIssues"></a>
# Known issues

- none

<a name="limitations"></a>
# Limitations and potential enhancements
Following frameworks are supported.

System.Data.SqlClient.SqlCommand.ExecuteScalar
System.Data.SqlClient.SqlCommand.+ctor(System.String)
System.Data.SqlClient.SqlCommand.+ctor(System.String,System.Data.SqlClient.SqlConnection)
System.Data.SqlClient.SqlCommand.+ctor(System.String,System.Data.SqlClient.SqlConnection,System.Data.SqlClient.SqlTransaction)
System.Data.SqlClient.SqlCommand.BeginExecuteNonQuery()
System.Data.SqlClient.SqlCommand.BeginExecuteNonQuery(System.AsyncCallback,System.Object)
System.Data.SqlClient.SqlCommand.BeginExecuteReader()
System.Data.SqlClient.SqlCommand.BeginExecuteReader(System.AsyncCallback,System.Object)
System.Data.SqlClient.SqlCommand.BeginExecuteReader(System.AsyncCallback,System.Object,System.Data.CommandBehavior)
System.Data.SqlClient.SqlCommand.BeginExecuteReader(System.Data.CommandBehavior)
System.Data.SqlClient.SqlCommand.BeginExecuteXmlReader()
System.Data.SqlClient.SqlCommand.BeginExecuteXmlReader(System.AsyncCallback,System.Object)
System.Data.SqlClient.SqlCommand.ExecuteDbDataReader(System.Data.CommandBehavior)
System.Data.SqlClient.SqlCommand.ExecuteDbDataReaderAsync(System.Data.CommandBehavior,System.Threading.CancellationToken)
System.Data.SqlClient.SqlCommand.ExecuteNonQuery()
System.Data.SqlClient.SqlCommand.ExecuteNonQueryAsync()
System.Data.SqlClient.SqlCommand.ExecuteNonQueryAsync(System.Threading.CancellationToken)
System.Data.SqlClient.SqlCommand.ExecuteReader()
System.Data.Common DbCommand.ExecuteReader()
System.Data.OleDb.OleDbCommand.ExecuteReader()
IBM.Data.DB2.DB2Command.ExecuteReader
IBM.Data.DB2.DB2Command.ExecuteScalar
IBM.Data.DB2.DB2Command.ExecuteNonQuery
IBM.Data.DB2.DB2Command.ExecuteScalar
System.Data.SqlClient.SqlCommand.ExecuteReader(System.Data.CommandBehavior)
System.Data.SqlClient.SqlCommand.ExecuteReaderAsync()
System.Data.SqlClient.SqlCommand.ExecuteReaderAsync(System.Threading.CancellationToken)
System.Data.SqlClient.SqlCommand.ExecuteReaderAsync(System.Data.CommandBehavior)
System.Data.SqlClient.SqlCommand.ExecuteReaderAsync(System.Data.CommandBehavior,System.Threading.CancellationToken)
System.Data.SqlClient.SqlCommand.ExecuteScalar()
System.Data.SqlClient.SqlCommand.ExecuteScalarAsync()
System.Data.SqlClient.SqlCommand.ExecuteScalarAsync(System.Threading.CancellationToken)
System.Data.SqlClient.SqlCommand.ExecuteXmlReader()
System.Data.SqlClient.SqlCommand.ExecuteXmlReaderAsync()
System.Data.SqlClient.SqlCommand.ExecuteXmlReaderAsync(System.Threading.CancellationToken)
System.Data.SqlClient.SqlDataAdapter.Fill(System.Int32,System.Int32,System.Data.DataTable[])
System.Data.SqlClient.SqlDataAdapter.Fill(System.Data.DataSet)
System.Data.SqlClient.SqlDataAdapter.Fill(System.Data.DataSet,System.Int32,System.Int32,System.String)
System.Data.SqlClient.SqlDataAdapter.Fill(System.Data.DataSet,System.String)
System.Data.SqlClient.SqlDataAdapter.Fill(System.Data.DataTable)
System.Data.SqlClient.SqlDataAdapter.FillSchema(System.Data.DataSet,System.Data.SchemaType)
System.Data.SqlClient.SqlDataAdapter.FillSchema(System.Data.DataSet,System.Data.SchemaType,System.String)
System.Data.SqlClient.SqlDataAdapter.FillSchema(System.Data.DataTable,System.Data.SchemaType)
System.Data.SqlClient.SqlDataAdapter.set_DeleteCommand(System.Data.Common.DbCommand)
System.Data.SqlClient.SqlDataAdapter.set_DeleteCommand(System.Data.IDbCommand)
System.Data.SqlClient.SqlDataAdapter.set_DeleteCommand(System.Data.SqlClient.SqlCommand)
System.Data.SqlClient.SqlDataAdapter.set_InsertCommand(System.Data.Common.DbCommand)
System.Data.SqlClient.SqlDataAdapter.set_InsertCommand(System.Data.IDbCommand)
System.Data.SqlClient.SqlDataAdapter.set_InsertCommand(System.Data.SqlClient.SqlCommand)
System.Data.SqlClient.SqlDataAdapter.set_UpdateCommand(System.Data.Common.DbCommand)
System.Data.SqlClient.SqlDataAdapter.set_UpdateCommand(System.Data.IDbCommand)
System.Data.SqlClient.SqlDataAdapter.set_UpdateCommand(System.Data.SqlClient.SqlCommand)

<a name="rn"></a>
# Release Notes

## Version 1.0.0 Release Notes
* Initial version created by Cast labs Community.
