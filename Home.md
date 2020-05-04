Welcome to the PCAxis.Sql wiki!

This should probably be placed somewhere else, but untill we make guidelines:

There is a bug for MSSQL, when both sum and npm is used. Work on this is done the branch "npm_mssql"


It fails on the execution of a sql from PXSqlData_24.cs  with an Microsoft.Data.SqlClient.SqlException: Cannot perform an aggregate function on an expression containing an aggregate or a subquery. 
To reproduce with the Lativan db, In "Select values from Group" 
Check Show aggregated values
Select e.g. "Afrikas valstis .."
Click "Select as aggregated values"
select and click "Select values and return to .."

