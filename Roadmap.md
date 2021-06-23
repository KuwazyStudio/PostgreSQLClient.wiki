# Roadmap

To the current actor, execute () returns an array that can contain non-native types, it is expected in the next version that execute () returns an array object "PostgreSQLQueryResult" which gives more info on the result of the query. The data will be of native GDscript type.

Exemple:
```
class PostgreSQLQueryResult:
	## Specifies the number of fields in a row (can be zero).
	var number_of_fields_in_a_row := 0

	## Row description
	var row_description := []
	
	## Data row
	var data_row := []
	
	## This is usually a single word that identifies which SQL command was completed.
	var command_tag: String
```
The class could also include functions to sort values ​​and get values ​​according to specific conditions such as a function that returns all the values ​​of a field.


Next, I will need to provide the conversion table from postgres types to native GDscript types in the documentation.

I need to fix the ssl / tls connection