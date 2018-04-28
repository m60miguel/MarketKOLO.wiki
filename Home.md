# **PROYECTO MARKETPLACE**
## **Explicación arquitectural - MarketPlace KOLO**

<a href=”https://www.justinmind.com/usernote/tests/32678627/32843350/32843896/index.html”>https://www.justinmind.com/usernote/tests/32678627/32843350/32843896/index.html</a>.

## **DTO**

## **Logic**

## **Servicios REST**
<p>Para cada tabla se crea una variable de tipo XxxLogic con el cual vamos a llamar los métodos de tipo CRUD (Create, Read, Update y Delete), y estos métodos los vamos a utilizar en funciones GET, POST, PUT y DELETE de tipo XxxDTO</p>
<br>
1. Primero, creamos una función que nos traiga una lista de todos los campos de la tabla utilizada.<br>
2. Segundo, creamos una función en la cuál obtenemos el campo que requerimos de acuerdo al valor id que enviemos en la solicitud GET.<br>
3. Tercero, creamos una función para generar un nuevo valor para la tabla de vamos a utilizar y el resultado lo retornaremos a la clase tipo DTO de la tabla utilizada.<br>
4. Luego, creamos una función para actualizar un valor de la tabla con base en la id y nos retorne el nuevo valor dependiendo si existe o no la entidad llamada con la id.<br>
5. Por último, creamos una función para eliminar un valor almacenado en la tabla con base en el parámetro id enviado para que lo busque y una vez encontrado lo borre.<br>