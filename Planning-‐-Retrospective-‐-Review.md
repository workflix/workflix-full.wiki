# Sprint 0


## 17/04 - Planning - Sprint 0

**Fecha: 17/04 al 28/04**

**_Objetivo del Sprint 0_**

[Respuesta a preguntas iniciales](https://github.com/workflix/workflix-full/discussions/3#discussioncomment-9241146)

1- Definir los roles de los miembros del equipo Scrum (Scrum master y Developer team). Documentar en la Wiki del Proyecto.

2- Evaluar el contenido y distribución previa de la tienda para que se adecue al nuevo desarrollo de e-commerce / carrito de compras, analizando los requerimientos necesarios. Lo mismo ocurrirá con la App.

3- Plantear Historias de Usuarios en base a los requerimientos del proyecto teniendo en cuenta una redacción y nomenclatura adecuada, ej “#US01 Como usuario quiero registrarme en el sitio web para comprar uno o varios productos” y su respectivos criterios de aceptación. Pueden utilizar la siguiente plantilla: [Plantilla Historias de Usuario] https://docs.google.com/document/d/1Pvq4_7oNmmNjZ0E0wvCrcIfhURcp9fJ7/edit

4- Definir la documentación del proyecto mediante el documento https://docs.google.com/document/d/1Pvq4_7oNmmNjZ0E0wvCrcIfhURcp9fJ7/edit

5- Crear un proyecto estilo kanban en Github. 

6- Definir la estructura de páginas en la Wiki del repositorio en github a fin de poder documentar: Nombre y apellido de los integrantes del equipo como así también los roles de cada quién, registro de ceremonias de scrum: planning, review y retrospective (para esta última es importante publicar además el plan de mejora a ejecutar en la siguiente iteración), documento del proyecto. 

**Asistentes:**

* Scrum Master - Alvarez Natalia Beatriz
* Product Owner- Prof. Viviana Guillen

_Developers:_ 

* Diaz, Yandira 
* Giménez, Diego
* Alvarez,Natalia
* Troncoso, Braian
* López, Erick
* Lorenti, Valentino
* Gómez, Mariela Beatriz

**Agenda:**

* Revisión del backlog del producto.
* Selección de elementos del backlog para el Sprint 0
* Estimación de esfuerzo y definición de criterios de aceptación.
* Compromiso del equipo.
* Desarrollo de la Planificación del Sprint:

**Revisión del backlog del producto:**

_Se revisó el backlog del producto actual y se seleccionaron elementos del backlog para el Sprint 0, el equipo discutió y seleccionó historias de usuario para el Sprint 0, en conjunto con estimación de esfuerzo y definición de criterios de aceptación_

_El equipo estimó el esfuerzo necesario para completar las historias de usuario seleccionadas. Se definieron los criterios de aceptación para cada historia de usuario._

**Compromiso del equipo:**

1. El equipo se comprometió a completar las tareas seleccionadas para el Sprint 0
2. La fecha de finalización del Sprint se estableció en 28/04/2024

_____
### 24/04 - Review - Sprint 0

**Agenda:**

* _Comentarios sobre los requerimientos completados._

* _Obtención de comentarios de developers._

* _Revisión de los resultados en comparación con el objetivo del Sprint._

**Desarrollo de la Revisión del Sprint:**
* _El equipo mostró los requerimientos desarrollados durante el Sprint 0:_ Se completó la wiki, el documento IEEE830, se realizó  el mapa de el sitio, se comenzó con la maquetación de algunas páginas, se pusieron en funcionamiento ambas aplicaciones y se estableció cuales iban a ser las mejoras.

* _Se revisaron los resultados en comparación con el objetivo del Sprint:_ Se alcanzaron los objetivos del Sprint

___
### 28/04 - Retrospective - Sprint 0

**Agenda:**

* _Identificación de puntos fuertes._
* _Identificación de áreas de mejora._
* _Planificación de acciones para el próximo Sprint._

#### </div><br /></b>**Desarrollo de la Retrospectiva del Sprint:**

_Identificación de puntos fuertes:_

El equipo identificó las prácticas y procesos que funcionaron bien durante el Sprint 0 identificación de áreas de mejora:

Se discutieron las áreas en las que el equipo podría mejorar su rendimiento y eficiencia.

**¿Qué queremos mejorar?**

El compromiso de algunos integrantes del grupo aún es un tema a mejorar ya que es muy difícil trabajar si no todos se dedican al 100% en el proyecto.
El compromiso en avisar si no se llega a cumplir con los tiempos de alguna tarea. Es muy importante mantener al equipo informado de cualquier contratiempo que pudiera surgirnos para reasignar las tareas sin perjudicar a los demás miembros.

**¿Qué hicimos bien?**

Pudimos ayudarnos y colaborar para finalizar algunas tareas que quedaban pendientes.
La comunicación entre compañeros ha empezado a mejorar, con escucha mas activa.
Fuimos ajustando la cantidad de meetings de acuerdo a las necesidades del momento, eso nos ayudó a poder estar al día con las novedades de todo el equipo.

**¿Qué debemos empezar a hacer?**

Asignarnos las tareas que sabemos que vamos a poder concluir, para que así no haya contratiempos ni retrasos y se pueda continuar avanzando en el proyecto de manera prolija.
Seguiremos reforzando la comunicación. 




#### </div><br /></b>**Planificación de acciones para el próximo Sprint:**

_**Se identificaron la mejoras a llevar adelante en los dos productos:**_ 
* Implementaremos una estética coincidente en ambas aplicaciones.
* Agregaremos una página institucional, con información de Workflix, que direccione a la web o a descargar la app.
* Haremos coincidir la misma base de datos de profesionales tanto en la web como en la aplicación móvil.
* Incluiremos, en la aplicación móvil, un botón que direccione a la página web.
* Agregaremos una activity para poder visualizar los profesionales mejor valorados.
* Pondremos en funcionamiento la sección para restablecer la contraseña.
* Activaremos la búsqueda por rubro profesional en ambas aplicaciones.
* En la aplicación móvil, se podrá contactar por WhatsApp a los profesionales.
* Realizaremos pruebas de testing, sobre todo en el sitio web, en donde no se llevaron adelante con anterioridad.
</div>




***

# Sprint 1

## 29/04 - Planning - Sprint 1

**Fecha: 29/04 al 15/05**

**_Objetivo del Sprint 1_**

La aplicación web debe tener los siguiente:

**FrontEnd**

Producción de una aplicación web SPA a partir de la maqueta definida en el Módulo FullStack. Debe incluir como mínimo los componentes de: landing page, dashboard, galería de productos con posibilidad de acceder a la descripción de los productos y su correspondiente compra, quienes somos y contacto.
Sistema de rutas para permitir la navegación
Formularios login y registro con sus respectivas validaciones y mensajes personalizados al usuario. Ej. validar por tipos de inputs (text, number, email, date, select, según lo que se requiera), agregar maxlenght y minlenght en los campos nombres, apellido, si solicitan DNI, usar MIN=1000000 MAX=99999999, por ejemplo. 
Implementación del enlace de datos (data binding) entre los componentes (*.component.ts) y los templates (*.component.html).
Implementación de servicios que provean de datos a los respectivos componentes.
Formularios reactivos. Tablero de control (Gestión) o Dashboard con la implementación del carrito. Conexión con backend para recuperar los datos de los productos/servicios y detalles de producto/servicios. Conexión con el backend para el registro e inicio de sesión. Agregar rutas protegidas a la navegación en base al usuario autenticado/autorizado. 
Definición de la Api Rest y los endpoints necesarios para las funcionalidades. 

**Backend**

DER, Modelo Relacional, Script de la base de datos todo actualizado, 
Modelo de Caso de Uso y Diagrama de Clases .(1 mínimo. Ej. CRUD de Producto o Servicio).
Creación de Apis Rest para: manipular los productos (alta, baja, modificación, lectura, listar), para el carrito de compras y finalmente para lograr la autenticación (login y registro de usuario).

#### </div><br /></b>**Asistentes:**

* Scrum Master - Alvarez Natalia Beatriz

_Developers:_ 

* Diaz, Yandira 
* Giménez, Diego
* Alvarez,Natalia
* Troncoso, Braian
* López, Erick
* Lorenti, Valentino
* Gómez, Mariela Beatriz

**Agenda:**

* Revisión del backlog del producto.
* Selección de elementos del backlog para el Sprint 1
* Estimación de esfuerzo y definición de criterios de aceptación.
* Compromiso del equipo.
* Desarrollo de la Planificación del Sprint:

**Revisión del backlog del producto:**

_Se revisó el backlog del producto actual, se agregaron nuevas tareas y se seleccionaron elementos del backlog para el Sprint 1, el equipo discutió y seleccionó historias de usuario y tareas para el Sprint 1, en conjunto con estimación de esfuerzo y definición de criterios de aceptación_

_El equipo estimó el esfuerzo necesario para completar las tareas seleccionadas. Se definieron los criterios de aceptación para cada historia de usuario. La historia de usuario estará completa cuando cumpla todos las tareas que la componen (Frontend y Backend), a su vez cada tarea puede contener sub-tareas_

**Compromiso del equipo:**

1. El equipo se comprometió a completar las tareas seleccionadas para el Sprint 1.
2. La fecha de finalización del Sprint se estableció en 13/05/2024.

**Desarrollo de la Planificación del Sprint:**

Se hará un nuevo diseño en la ingeniería de la página web, debido a que queremos utilizar la misma base de datos para ambos proyectos. Para esto debemos migrar, a un proyecto nuevo, todos los componentes del proyecto anterior, evaluar cuales sirven, descartar los que no sirven y rearmar toda la página para que cumpla con los requerimientos solicitados.

_____
### 13/05 - Review - Sprint 1

[Enlace a Review en tablero](https://ideaboardz.com/for/Review%2017%2F05/5284920)
___
### 13/05 - Retrospective - Sprint 1

[Enlace a Retrospective en tablero](https://ideaboardz.com/for/Retrospective%2017%2F05%2F2024%20-%20Workflix/5284922)

***
# Sprint 2

## 18/05 - Planning - Sprint 2

**Fecha: 15/05 al 03/06**

**_Objetivo del Sprint 2_**

Para este Sprint se requiere lo siguiente:

* Generar un archivo Readme.md con el proyecto nuevo, en coherencia con lo presentado
* Realizar al menos un caso de Testing para la aplicación Web y otro para la App Móvil.
* Aplicar accesibilidad dentro del proyecto web/móvil
* Definir en algún punto la seguridad tanto en la aplicación Web como en la App Móvil.
* Que la aplicación funcione y compile correctamente.
* Navegabilidad completa entre las activitys, funcionando los botones correctamente, regresando al punto principal	
* Crear una página de contacto	
* AplicaR estética coherente en estilos y colores, imágenes, etc.	
* Crear un login funcional (que se conecte con algún método sugerido)	
* CRUD básico funcional de productos o servicios y otro de usuarios	
* Logra gestionar una persistencia de datos


**Asistentes:**

* Scrum Master - Alvarez Natalia Beatriz

_Developers:_ 

* Diaz, Yandira 
* Giménez, Diego
* Alvarez,Natalia
* Troncoso, Braian
* López, Erick
* Lorenti, Valentino
* Gómez, Mariela Beatriz

**Agenda:**

* Revisión del backlog del producto.
* Selección de elementos del backlog para el Sprint 1
* Estimación de esfuerzo y definición de criterios de aceptación.
* Compromiso del equipo.
* Desarrollo de la Planificación del Sprint:

**Revisión del backlog del producto:**

Se revisó el Product Backlog para este sprint, las tareas son las que estaban planteadas en el Sprint 0 para la app móvil de acuerdo a las US. Además se sumaron otras sobre mejoras para la web y la app móvil.

**Selección de elementos del backlog para el Sprint 1**

Todas las tareas en el Product Backlog hay que realizarlas en este Sprint, priorizando las más importantes de acuerdo a los requerimientos.

**Estimación de esfuerzo y definición de criterios de aceptación**

El criterio de aceptación de una tarea depende de la tarea misma. 
* Si es un html o una activity: debe ser responsive - debe contar con todos los campos requeridos en la página - La estética debe ser acorde al conjunto.
* Si es de funcionalidad: debo comprobar que el código realmente funciones y realice lo que dice la tarea antes de hacer Pull Request.

En ambos casos se debe comprobar que lo hecho no afecte al resto del proyecto y que todo siga funcionando como lo venía haciendo. Si no está terminado no se acepta la Pull Request. Se sigue trabajando en ramas por tareas, no se sube nada directo a develop sin pasar por Pull Request.


**Compromiso del equipo.**

Cada uno se compromete a tomar tareas que puede realizar.
La fecha de finalización del Sprint se estableció en 03/06/2024

**Desarrollo de la Planificación del Sprint 2:**

Comprobamos el funcionamiento de la App Móvil. La misma trae los profesionales agregados a la base de datos pero no muestra las fotos. Funciona el Registro, pero no el Login. Encontramos alguanos bug y mejoras para realizar y se abriran las tareas correspondiente.
Trabajaremos sobre las mejoras y bug que hemos detectado en la app móvil y en la página web. Nos asignaremos tareas de acuerdo a nuestras posibilidades. Tenemos que tener en cuenta los tiempos de cierre para poder testear todo con anticipación, con lo cual trataremos de tener todo listo para el 30/05.

_____
### 03/06 - Review - Sprint 2

**Agenda:**

* _Comentarios sobre los requerimientos completados._

* _Obtención de comentarios de developers._

* _Revisión de los resultados en comparación con el objetivo del Sprint._

**Desarrollo de la Revisión del Sprint:**

* _El equipo mostró los requerimientos desarrollados durante el Sprint 2.

* _Se revisaron los resultados en comparación con el objetivo del Sprint.


[Enlace a Review en tablero](https://ideaboardz.com/for/Review%2003%2F06%2F2024%20-%20Workflix/5290933)
___
### 03/06 - Retrospective - Sprint 2

**Agenda:**

* _Identificación de puntos fuertes._
* _Identificación de áreas de mejora._
* _Planificación de acciones para el próximo Sprint._

#### </div><br /></b>**Desarrollo de la Retrospectiva del Sprint:**

_Identificación de puntos fuertes:_

El equipo identificó las prácticas y procesos que funcionaron bien durante el Sprint 2 identificación de áreas de mejora:

Se discutieron las áreas en las que el equipo podría mejorar su rendimiento y eficiencia.

[Enlace a Retrospective en tablero](https://ideaboardz.com/for/Retrospective%2003%2F06%2F2024%20-%20Workflix/5290934)






