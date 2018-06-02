# **PROYECTO MARKETPLACE KOLO**
## **Explicación arquitectural**

<a href=”https://www.justinmind.com/usernote/tests/35187452/35187508/35187510/index.html”>https://www.justinmind.com/usernote/tests/35187452/35187508/35187510/index.html</a>.

## **DTO**
<p>Con base en las variables creadas en cada entidad, procedemos a crear sus respectivos métodos GET y SET y lego procedemos a crear lo siguiente:</p>
<br>
* Creamos un método de tipo Entity para proceder a enviar los datos que ingresamos en las variables de tipo SET que respectivamente asociamos al principio.<br>
* Luego, creamos un método de tipo DTO para traer los datos almacenados en las entidades, las variables que vamos a utilizar son los tipos GET asociados al principio y se van a traer solo los datos que se estén llamando en la cada variable utilizada, es decir, dato por dato.<br>
* Por último, creamos un método lista de tipo DTO, en el cuál vamos a traer una lista de todos los datos que están almacenados en la tabla-entidad utilizada haciendo un recorrido de cada dato que está ingresado en esa entidad.<br>

## **Logic**
<p>Se empieza creando una variable de tipo Persistence de la tabla con la que va a trabajar. Luego, procedemos a realizar lo siguiente:</p>
<br>
* Creamos un método lista de tipo Entity en el cuál vamos a obtener todos los objetos que están en la tabla de la entidad.<br>
* Luego, creamos otro método de tipo Entity en el cuál vamos a traer un objeto de la tabla-entidad con la que estamos trabajando. Este objeto lo llamamos ingresando como parámetro el id.<br>
* Siguiente, realizamos un método de tipo Entity que va a crear un nuevo objeto y retorne el objeto creado.<br>
* Después, vamos a crear un método de tipo Entity que va a actualizar los valores del objeto en el que estamos trabajando. Debemos ingresar como parámetro el id del objeto y una vez encontrado procederá a actualizar los valores en la tabla de la entidad.<br>
* Por último, procedemos a crear un método vacio que ingresando como parámetro el ib del objeto en el estamos trabajando, eliminará ese objeto en la tabla de la entidad.<br>

## **Servicios REST**
<p>Para cada tabla se crea una variable de tipo XxxLogic con el cual vamos a llamar los métodos de tipo CRUD (Create, Read, Update y Delete), y estos métodos los vamos a utilizar en funciones GET, POST, PUT y DELETE de tipo XxxDTO</p>
<br>
1. Primero, creamos una función que nos traiga una lista de todos los campos de la tabla utilizada.<br>
2. Segundo, creamos una función en la cuál obtenemos el campo que requerimos de acuerdo al valor id que enviemos en la solicitud GET.<br>
3. Tercero, creamos una función para generar un nuevo valor para la tabla de vamos a utilizar y el resultado lo retornaremos a la clase tipo DTO de la tabla utilizada.<br>
4. Luego, creamos una función para actualizar un valor de la tabla con base en la id y nos retorne el nuevo valor dependiendo si existe o no la entidad llamada con la id.<br>
5. Por último, creamos una función para eliminar un valor almacenado en la tabla con base en el parámetro id enviado para que lo busque y una vez encontrado lo borre.<br>

## **Vista**
<p>El consumo de los servicios del MarketPlace KOLO consta de tres pasos:</p>
<br>
1. Se implementa una interfaz Java Persistence para realizar los procesos de creación, actualización, eliminación y de busqueda (general, por id y por nombre) consumiendo los datos generados por cada Entity.<br>
2. Luego se implementa una interfaz Java Beam pra realizar los consumos de los datos que se procesaron en cada persistencia (Transacciones), lo que genera poder realizar desarrollo de procesos más enfocados al negocio. En este punto se utilizan los procesos del punto anterior para utlizarlos en una clase en concreto (p.e. creación producto, actualización producto, eliminación producto, y búsqueda de un producto por su id, nombre o todos los productos).<br>
3. Se implementa una interfaz JAX-RS para el consumo de los servicios web REST; entre ellas se utilizan anotaciones para el consumo de los servicios que vamos a necesitar: @GET, @POST, @PUT y @DELETE<br>