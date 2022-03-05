Welcome to the lowlydba.sqlserver wiki! This is very much under construction 🚧 .

## Module Output Guidelines

* Changed: Add a `data` dictionary to the results that resembles the raw output of the relevant DbaTools function(s) as closely as possible.
* Unchanged: No `data` dictionary required, optional basic information (ComputerName, SqlInstance, object name, etc.)

### check_mode 

* Changed: If possible, add a `data` dictionary to the results that mocks the output from the non-check mode results. This may not always be possible.
* Unchanged: No `data` dictionary required, optional basic information (ComputerName, SqlInstance, object name, etc.)

