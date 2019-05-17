
 * Modulos de clasificacion y tipificacion de pacientes 

#### Tipificacion

* Crud : /typification

* All: /typification
* Delete: /typification/:id
* Post: /typification
  * Ejemplo de post:

```
{
	"name":"fumador",
	"description":"Persona que fuma mas de 2 veces al dia"
}
```

  * Ejemplo de objeto

```
{
    "_id": "5cde1f35a4939030754943fe",
    "name": "fumador",
    "description": "Persona que fuma mas de 2 veces al dia",
    "createdAt": "2019-05-17T02:40:53.147Z",
    "updatedAt": "2019-05-17T02:40:53.147Z",
    "__v": 0
}

```


#### Clasificacion



* Crud : /typification

* All: /typification
* Delete: /typification/:id
* Post: /typification
  * Ejemplo de post:

```
{
	"name":"fumador",
	"description":"Persona que fuma mas de 2 veces al dia",
	"typifications":["5cde1f35a4939030754943fe"]
}
```
 * Nota: si no existen los items dentro del array de typifications en la base de datos, estos no se incluyen

  * Ejemplo de objeto

```
 {
        "typifications": [
            "5cde1f35a4939030754943fe"
        ],
        "_id": "5cde25dd0df8793d8193c64c",
        "name": "fumador",
        "description": "Persona que fuma mas de 2 veces al dia",
        "createdAt": "2019-05-17T03:09:17.247Z",
        "updatedAt": "2019-05-17T03:09:17.247Z",
        "__v": 0
    }

```
