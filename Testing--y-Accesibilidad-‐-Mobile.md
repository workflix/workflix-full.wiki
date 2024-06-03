### Casos de Prueba

| id | Objetivo | Prioridad | Trazabilidad | Precondiciones | Entradas | Resultados esperados | Resultados reales |
| --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| CP1 | Ingresar a WorkflixApp como visitante | 1 | Ingresar a WorkflixApp y presionar Ver Profesionales | Tener instalada la aplicación WorkfixApp para Android | Presionar botón Ver Profesionales | La aplicación debe dirigirse al catálogo de profesionales| La aplicación se dirige al catálogo de profesionales y lo muestra en pantalla |
| CP2 | Ingresar a WorkflixApp como usuario registrado | 2 | Ingresar a WorkflixApp y presionar botón Ingresar | Tener instalda la aplicación WorkflixApp para Android | Presionar botón Ingresar | La aplicación debe dirigirse a la pantalla Login | La aplicación muestra la pantalla Login |
| CP3 | Ingresar a WorkflixApp como usuario registrado sin datos de entrada | 3 | Ingresar en WorkflixApp a la pantalla Login, presionar el botón Iniciar Sesión sin cargar datos | Tener instalda la aplicación WorkflixApp para Android | Presionar botón Iniciar Sesión sin cargar datos | La aplicación debe mostrar una alerta para que los datos sean cargados | La aplicación muestra una alerta en "Ingrese correo" |
| CP4 | Ingresar a WorkflixApp como usuario registrado con correo y sin contraseña | 4 | Ingresar en WorkflixApp a la pantalla Login, presionar el botón Iniciar Sesión habiendo ingresado un correo y ninguna contraseña | Tener instalda la aplicación WorkflixApp para Android | Presionar botón Iniciar Sesión con correo cargado y sin contraseña | La aplicación debe mostrar una alerta en el campo "Ingrese su clave" para que los datos sean cargados | La aplicación muestra una alerta en "Ingrese su clave" |
| CP5 | Ingresar a WorkflixApp como usuario registrado sin correo y con contraseña | 5 | Ingresar en WorkflixApp a la pantalla Login, presionar el botón Iniciar Sesión sin haber ingresado un correo y con contraseña ingresada | Tener instalda la aplicación WorkflixApp para Android | Presionar botón Iniciar Sesión sin correo cargado y con contraseña ingresada | La aplicación debe mostrar una alerta en el campo "Ingrese su correo" para que los datos sean cargados | La aplicación muestra una alerta en "Ingrese su correo" para que los datos sean cargados |
| CP6 | Ingresar a WorkflixApp como usuario registrado con correo y con contraseña correctos | 6 | Ingresar en WorkflixApp a la pantalla Login, presionar el botón Iniciar Sesión habiendo ingresado correo y contraseña correctamente | Tener instalda la aplicación WorkflixApp para Android | Presionar botón Iniciar Sesión con correo y contraseña correctos | La aplicación debe dirigirse a la página principal | La aplicación dirige a la página principal |
| CP7 | Ver Menú Desplegable | 7 | Ingresar a WorkflixApp y presionar menú desplegable | Tener instalada la aplicación WorkfixApp para Android | Presionar el botón de menú (tres líneas) que se encuentra en la esquina superior izquierda | Se debe desplegar un menú con opciones de navegabilidad |Se despliega un menú de opciones para navegar en la aplicación |

## Detalle de evidencia:

CP1:

<image src="https://github.com/workflix/workflix-full/assets/99927474/4e11a9a3-48f7-4843-87c1-1548d71bc64f" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/e1568ff1-af28-4ca1-abe8-179ec65e6727" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/537c03ba-41e3-4746-b1ba-26b489c3c001" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/e1ff30fe-e181-42e2-a276-d1df41fbfaf1" width="20%">

CP2:

<image src="https://github.com/workflix/workflix-full/assets/99927474/4e11a9a3-48f7-4843-87c1-1548d71bc64f" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/e1568ff1-af28-4ca1-abe8-179ec65e6727" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/77bb0954-14fb-4dbc-a14f-c0315027a068" width="20%">

CP3:

<image src="https://github.com/workflix/workflix-full/assets/99927474/4e11a9a3-48f7-4843-87c1-1548d71bc64f" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/e1568ff1-af28-4ca1-abe8-179ec65e6727" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/12abb469-f3bd-4cf7-acf3-e1023cd43b5e" width="20%">

CP4:

<image src="https://github.com/workflix/workflix-full/assets/99927474/4e11a9a3-48f7-4843-87c1-1548d71bc64f" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/e1568ff1-af28-4ca1-abe8-179ec65e6727" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/35e3921a-7ef2-4b63-b509-70007c61be2b" width="20%">

CP5:

<image src="https://github.com/workflix/workflix-full/assets/99927474/4e11a9a3-48f7-4843-87c1-1548d71bc64f" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/e1568ff1-af28-4ca1-abe8-179ec65e6727" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/aabc42bc-b384-43b3-8d28-7b370a30b6f9" width="20%">


CP6:

<image src="https://github.com/workflix/workflix-full/assets/99927474/4e11a9a3-48f7-4843-87c1-1548d71bc64f" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/e1568ff1-af28-4ca1-abe8-179ec65e6727" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/8c740543-0b5c-40e1-a098-c075047e8679" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/1caaa796-e24d-47f1-84cd-6db7548e6884" width="20%">

CP7:

<image src="https://github.com/workflix/workflix-full/assets/99927474/4e11a9a3-48f7-4843-87c1-1548d71bc64f" width="20%">
***
<image src="https://github.com/workflix/workflix-full/assets/99927474/f55dc148-ed65-457a-a3c9-e3197c057ca9" width="20%">



## Video de Accesibilidad

[Link a video](https://youtube.com/shorts/BTqrAS-Wtgo)