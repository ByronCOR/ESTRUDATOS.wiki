![image](https://github.com/user-attachments/assets/8594c119-d2ce-4dca-ab82-00db0351f99f)
SELECT JSON_EXTRACT('{"a": 1, "b": 2, "c": 3}', '$.b') AS 'Result';
SELECT id, 
  belongs_to_collection
	JSON_EXTRACT(belongs_to_collection, '$.id') AS Id_belongs_to_collection, 
	JSON_EXTRACT(belongs_to_collection, '$.name') AS name_belongs_to_collection 	
FROM Small01 ;

NELSON OSWALDO PIEDRA PULLAGUARI  a  Todos 9:46
SELECT JSON_EXTRACT("{'id': 96665, 'name': 'Dumb and Dumber Collection', 'poster_path': '/fdB86tl7SKIBWZzm0CbrYjOdE1K.jpg', 'backdrop_path': '/saUnj5K6buVafDfLfTozDH2eqdC.jpg'}", '$.name') AS 'Result';

NELSON OSWALDO PIEDRA PULLAGUARI 9:54
SELECT id, 
  belongs_to_collection,
	JSON_EXTRACT(REPLACE(belongs_to_collection, "'", "\""), '$.id') AS Id_belongs_to_collection, 
	JSON_EXTRACT(REPLACE(belongs_to_collection, "'", "\""), '$.name') AS name_belongs_to_collection, 
	JSON_EXTRACT(REPLACE(belongs_to_collection, "'", "\""), '$.poster_path') AS poster_path_belongs_to_collection, 
	JSON_EXTRACT(REPLACE(belongs_to_collection, "'", "\""), '$.backdrop_path') AS backdrop_path_belongs_to_collection
FROM Small01 
WHERE LENGTH(belongs_to_collection) > 0;
