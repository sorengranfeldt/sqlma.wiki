# Stored Procedures
>![](Stored Procedures_capture.png)
The MA has the option to run stored procedures at certain points of the synchronization schedules. You can configure each Stored Procedure individually and emit some if they are not needed.

The MA supports six different stored procedures -

* Import
	* Pre-Import
	* Post-Import
* Export
	* Pre-Export
	* Post-Export
	* Pre-ObjectExport
	* Post-ObjectExport

## Import
You can configure two stored procedure to be run with your import synchronization. One to be run at the start of the import cycle and one to be run at the end of the import cycle.

### Pre-Import (Run before import)
This stored procedure takes two parameters.

* ImportType - a string parameter having either value 'Full' or 'Delta' depending on configuration of Run Profile.
* CustomData - a string parameter holding the delta watermark. The value type of this string will depend on the Delta Column Type selected. _Note_ that this could be 'Null' or blank so take appropriate action in stored procedure to handle this. This value can be used tom i.e. clean out old softdeleted values or do calculation of updated objects.

### Pre-Import (Run after import)
This stored procedure takes two parameters.

* ImportType - a string parameter having either value 'Full' or 'Delta' depending on configuration of Run Profile.
* CustomData - a string parameter holding the delta watermark. The value type of this string will depend on the Delta Column Type selected. _Note_ that this could be 'Null' or blank so take appropriate action in stored procedure to handle this. This value can be used tom i.e. clean out old softdeleted values or do calculation of updated objects.

## Export
You can configure two stored procedure to be run with your export synchronization. One to be run at the start of the export cycle and one to be run at the end of the export cycle.

### Pre-Export (Run before export)
This stored procedure takes one parameter.

* ExportType - a string parameter having either value 'Export' or 'Full Export'

### Pre-Export (Run after export)
This stored procedure takes one parameter.

* ExportType - a string parameter having either value 'Export' or 'Full Export'
Besides having stored procedures run before and after export, you can also configure stored procedure to be run before and after each object export. This allows you granular control over the individual objects, i.e. like taking a copy of the object about to be updated before it is actually updated, thereby allowing you to keep a history of changes to a particular object.

### Pre-ObjectExport (Run before export object)
This stored procedure takes two parameters.

* Anchor - the anchor value of the object being exported. Please note that this could be null if the export action is an Add and your tables are using data source generated ID's, i.e. using Identity Specification.
* Action - a string value indicating the action that set for the exported object. Will be either 'Add', 'Replace' or 'Delete'.

### Pre-ObjectExport (Run after export object)
This stored procedure takes two parameters.

* Anchor - the anchor value of the object being exported. Please note that this could be null if the export action is an Add and your tables are using data source generated ID's, i.e. using Identity Specification.
* Action - a string value indicating the action that set for the exported object. Will be either 'Add', 'Replace' or 'Delete'.

## Sample SQL Stored Procedures
Below are a few sample stored procedures that can work as a template for building your own.

This procedure template is the same for pre- and post-import, however the value of customdata could change before the call to the post-import procedure if you are using delta's, since this value is updated by the MA during import.
{code:sql}
create procedure [dbo](dbo).[preimport](preimport)
	@importtype nvarchar(50) = null,
	@customdata nvarchar(50) = null
as
begin
	-- log action to separate 'action' table
	insert into actions ([action](action), [actiontype](actiontype), [customdata](customdata)) values ('preimport', @importtype, @customdata);
end
{code:sql}

This template procedure supports pre- and post-export calls and has the one parameter passed with value of either 'Export' or 'Full Export'
{code:sql}
create procedure [dbo](dbo).[preexport](preexport)
	@exporttype nvarchar(50) = null
as
begin
	insert into actions ([action](action)) values ('preexport')
end
{code:sql}

This procedure supports pre- and post-objectexport, where  you can see that the anchor (@anchor) of the object being exported is passed along with action to be done on the particular object (@action). This template is the same for pre- and postexports.
{code:sql}
create procedure [dbo](dbo).[preobjectexport](preobjectexport)
	@anchor	uniqueidentifier,
	@action nvarchar(50)
as
begin
	-- log action to separate 'action' table
	insert into actions ([action](action), [anchor](anchor), [modtype](modtype)) values ('preobjectexport', @anchor, @action)
end
{code:sql}

Make sure to set the type of the @anchor parameter to the same type as you are using for the primary key in the single-value table.