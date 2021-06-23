# Roadmap

Currently execute () returns an array that can contain non-native types, it is expected in the next version that execute () will return an array object "PostgreSQLQueryResult" which gives more info on the result of the query. The data will be of native GDscript type.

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

	## Function that returns all the values ​​of a field.
	func get_field_value(field_name: String) -> Array:
		var values := []
		
		var fields_index: int
		
		for i in number_of_fields_in_a_row:
			if row_description[i]["field_name"] == field_name:
				fields_index = i
				
				break
		
		if fields_index == null:
			return values
			
		for data in data_row:
			values.append(data[fields_index])
		
		return values


	func blablablabla....
```
The class could also include functions to sort values ​​and get values ​​according to specific conditions such as a function that returns all the values ​​of a field.


Next, I will need to provide the conversion table from postgres types to native GDscript types in the documentation.

I need to fix the ssl / tls connection

clean the script from all `print()` and create a dedicated logging function

once all this is done, publish in AssetLIB






get rich and famous









I'm kidding there