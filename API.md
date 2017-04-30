# Login

## /login (POST)

Devuelve estado 200 si existe un email como el que se pasa en el body y si existe, que la contraseña es correcta.

Parámetros en el body del mensaje de la petición:

| Parámetro| Tipo |
| ----- | --------- |
| email | String | 
| password | String|

# Rol

## /rol/{email} (GET)

Devuelve el rol en el sistema del usuario cuyo email es pasado como parte de la petición.
* Respuesta: JSON con la siguiente forma: `{ "rol": "rolObtenidoDeLaOperacion" }`

# Crear trabajador

## /crearTrabajador (PUT)

Crea un nuevo trabajador en el sistema (si no existe ninguno, o un administrador con su mismo email) con los campos especificados en el body. Se comprobará por ciertos campos de la petición del body que quien realice la petición sea un administrador. Si todo ha ido bien, devuelve estado 200.

Parámetros en el body del mensaje de la petición:

| Parámetro| Tipo |
| ----- | --------- |
| emailTrabajador | String | 
| passwordTrabajador | String|
| emailAdmin | String|
| passwordAdmin | String|

# Crear administrador

## /crearAdministrador (PUT)

Crea un nuevo administrador en el sistema (si no existe ninguno, o un trabajador con su mismo email) con los campos especificados en el body. Se comprobará por ciertos campos de la petición del body que quien realice la petición sea un administrador. Si todo ha ido bien, devuelve estado 200.

Parámetros en el body del mensaje de la petición:

| Parámetro| Tipo |
| ----- | --------- |
| emailAdministrador | String | 
| passwordAdministrador | String|
| emailAdmin | String|
| passwordAdmin | String|

# Incidencias

## /incidencias (GET)

Devuelve todas las incidencias del sistema.

* Respuesta: JSON con la siguiente forma: `[
  {
    "id": "123456",
    "nombre": "Nombre",
    "descripcion": "Descripcion",
    "nombreEspacio": "Aula A.01",
    "nombreEdificio": "Torres Quevedo",
    "estado": "Sin asignar",
    "emailTrabajador": "asdf@asdf.com",
    "fecha": "23-04-2017",
    "grupo": 123
  }
]`

## /incidencias/{emailTrabajador} (GET)

Devuelve todas las incidencias del sistema asignadas al trabajador cuyo email se pasa como parte de la petición.

* Respuesta: JSON con la siguiente forma: `[
  {
    "id": "123456",
    "nombre": "Nombre",
    "descripcion": "Descripcion",
    "nombreEspacio": "Aula A.01",
    "nombreEdificio": "Torres Quevedo",
    "estado": "Sin asignar",
    "emailTrabajador": "asdf@asdf.com",
    "fecha": "23-04-2017",
    "grupo": 123
  }
]`

## /incidencias (PUT)

Crea una nueva incidencia en el sistema con los campos pasados en el body.

Parámetros en el body del mensaje de la petición:

| Parámetro| Tipo |
| ----- | --------- |
| idEspacio | String|
| nombre | String|
| descripcion | String|

Ejemplo petición: `{
	"nombre": "Algo raro",
	"descripcion": "No se",
	"idEspacio": "123456789"
}`

Devuelve estado 200 si todo ha ido bien.

## /incidencias (POST)

Asigna a una lista de incidencias pasadas en el body, a un trabajador cuyo email también viene en el body.

Parámetros en el body del mensaje de la petición:

| Parámetro| Tipo |
| ----- | --------- |
| emailTrabajador | String | 
| idsIncidencias | Lista<String>|

Ejemplo petición: `{
	"emailTrabajador": "trabajador@trabajador.com",
	"idsIncidencias": ["f9fbbbd4-5954-4c6a-982f-e3d36fcbfdae", "78043bc7-6dc3-48f2-ba8d-a20507db8669"]
}`

Devuelve estado 200 si todo ha ido bien.

## /incidencias/{grupoIncidencia} (POST)

Cambia el estado de las incidencias cuyo grupo forma parte de la petición al estado especificado en el body.

Parámetros en el body del mensaje de la petición:

| Parámetro| Tipo |
| ----- | --------- |
| estado | String |

Para que la petición tenga éxito, estado debe ser "En curso", "Invalido" o "Finalizado"

Ejemplo petición: `{
	"estado": "En curso"
}`

Devuelve estado 200 si todo ha ido bien.

# Edificios

## /edificios (GET)

Devuelve todas las incidencias del sistema asignadas al trabajador cuyo email se pasa como parte de la petición.

* Respuesta: JSON con la siguiente forma: `{
  "id": "123456789",
  "nombre": "Torres Quevedo",
  "horaApertura": "08:00",
  "horaCierre": "20:00",
  "mesesCerrado": [
    "Septiembre"
  ],
  "menuCafeteria": {
    "lunes": "Arroz con pollo",
    "martes": "Pollo con arroz",
    "miercoles": "Pasta al pesto",
    "jueves": "Linguini con tomate",
    "viernes": "Pizza"
  }
}`

## /edificios/{nombreEdificio} (GET)

Devuelve el edificio cuyo nombre se especifica en la petición.

* Respuesta: estado 500 si ha habido algún problema o JSON con la siguiente forma si todo ha ido bien: `{
  "id": "123456789",
  "nombre": "Torres Quevedo",
  "horaApertura": "08:00",
  "horaCierre": "20:00",
  "mesesCerrado": [
    "Septiembre"
  ],
  "menuCafeteria": {
    "lunes": "Arroz con pollo",
    "martes": "Pollo con arroz",
    "miercoles": "Pasta al pesto",
    "jueves": "Linguini con tomate",
    "viernes": "Pizza"
  }
}`

## /edificios/{nombreEdificio} (POST)

Actualiza la información del edificio cuyo nombre se especifica en la petición. La información viene en el body.

Parámetros en el body del mensaje de la petición:

| Parámetro| Tipo |
| ----- | --------- |
| horaApertura | String | 
| horaCierre | String |
| mesesCerrado | List<String> |
| menuCafeteria | JSON menu|

Un JSON menu tiene el siguiente formato:

| Parámetro| Tipo |
| ----- | --------- |
| lunes | String | 
| martes | String |
| miercoles | String |
| jueves | String |
| viernes | String |

Ejemplo petición: `{
	"horaApertura": "08:00",
	"horaCierre": "20:00",
	"mesesCerrado": ["Septiembre"],
	"menuCafeteria": {
		"lunes": "Arroz con pollo",
		"martes": "Pollo con arroz",
		"miercoles": "Pasta al pesto",
		"jueves": "Linguini con tomate",
		"viernes": "Pizza"
	}
}`

Devuelve estado 200 si todo ha ido bien.

# Espacios

## /espacios/{nombreEdificio} (GET)

Devuelve una lista de todos los espacios del edificio cuyo nombre se pasa como parte de la URL del sistema.

* Respuesta: JSON con la siguiente forma: `[
  {
    "id": "17184265-c64e-4506-9226-39edcbccb0b9",
    "informacionEspacio": {
      "idEspacio": "CRE.1065.00.020",
      "nombreEspacio": "PASILLO",
      "edifico": "Torres Quevedo"
    },
    "reservable": false
  },
]`

# Reservas

## /reservas (PUT)

Crea una nueva reserva en el sistema con la información proporcionada en el body.

Parámetros en el body del mensaje de la petición:

| Parámetro| Tipo |
| ----- | --------- |
| emailProfesor | String | 
| fecha | String | 
| hora | String | 
| idEspacioReservable | String | 

Para que la petición tenga éxito, el emailProfesor debe ser un email válido de un profesor de la Universidad de Zaragoza (se considera que esto será un email @unizar.es que no contenga números).

Ejemplo petición: `{
	"emailProfesor": "profesor@unizar.es",
	"fecha": "24/04/2017",
	"hora": "17:00",
	"idEspacioReservable": "123456789"
}`

Devuelve estado 200 si todo ha ido bien.