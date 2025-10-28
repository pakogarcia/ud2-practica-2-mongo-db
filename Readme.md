# Big Data Aplicado
## UD2 - Procesado y Presentación de Datos Almacenados
### Práctica 2 MongoDB

>   Recuerda que para hacer la prácticas puedes optar por cualquiera de la las 3 opciones.
>   - Instalarla en tu máquina local.
>   - Usar [Atlas MongoDB](https://www.mongodb.com/docs/atlas/getting-started/).
>   - Crear un contenedor docker.


- **Ejercicio 1**: Crea una base de datos con MongoDB llamada "db_pract2", así como una colección con nombre “Organizaciones” en la que importes el contenido del archivo dataset_organizaciones.json


Creo la base de datos y colección en Compass directamente


- **Ejercicio 2:** Sobre la base de datos "db_pract2" realizar las siguientes consultas sobre la colección "Organizaciones":

  - Obtén el número total de documentos que se han importado a la colección Organizaciones.
 
```
db.Organizaciones.count()
```

  - Muestra los datos de todas las organizaciones que se encuentran en la provincia de Burgos. ¿Cuántas organizaciones podemos encontrar ubicadas en la capital de la provincia?

```
db.Organizaciones.find({ "fields.provincia": "BURGOS" })
```

  - Busca todas las organizaciones que se encuentren en la ciudad de Ponferrada cuyo email de contacto pertenezca al dominio Gmail.

```
db.Organizaciones.find({"fields.localidad": "PONFERRADA","fields.email": /@gmail.com/ })
```
  - Extrae todas las organizaciones que se encuentren en la provincia de Valladolid o Soria.
```
db.Organizaciones.find({$or: [{"fields.provincia": "VALLADOLID" },{ "fields.provincia": "SORIA"}]} )
```


- **Ejercicio 3**: Añade a la base de datos "db_pract2" una colección con nombre “Veterinarios” en la que importes el contenido del archivo dataset_veterinarios.json

Creo base de datos y colección en Compass

- **Ejercicio 4**. Sobre la colección “Veterinarios” realizar las siguientes consultas:

  - Obtén el número total de veterinarios no jubilados en Andalucía.
```
db.Veterinarios.find(({"Metadata.0.Nombre}:"Andalucía",{"Metadata.1.Nombre}:"situación laboral")).count()
```

  - Extrae un listado de comunidades autónomas, ordenando los resultados de forma descendente y usando como campo de ordenación el número de colegiados no jubilados (campo Data).
```
db.Veterinarios.find({"MetaData.0.Variable.Codigo":"CCAA"},{"Metadata.1.Nombre":1}).sort({"Data.0.Valor":-1})
```

  - Muestra un listado de provincias con más de 50 profesionales en activo. Deberá aparecer ordenado de forma ascendente
```
db.Veterinarios.find({$or: [{ "MetaData.0.Variable.Codigo": "PROV" },{ "MetaData.1.Variable.Codigo": "PROV" }],"MetaData.1.Nombre": "Colegiados no jubilados","MetaData.2.Nombre": "Total","Data.0.Valor": { $gt: 50 }},{"MetaData.0.Nombre": 1,"Data.0.Valor": 1,_id: 0 }).sort({ "Data.0.Valor": 1 })
```
