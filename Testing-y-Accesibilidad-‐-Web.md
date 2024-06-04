
### Casos de Prueba

| id | Objetivo | Prioridad | Trazabilidad | Precondiciones | Entradas | Resultados esperados | Resultados reales |
| --- | ---- | ---- | ---- | ---- | ---- | ---- | ---- |
| CP1 | Ingresar a https://www.workflix.com.ar/ingresar, sin datos de entrada | 1 | Ingresar al sitio https://www.workflix.com.ar/ingresar, presionar Ingresar | Conectarse al sitio web workflix/ingresar | Correo eléctronico y clave sin valor | Visualizar un mensaje de que los datos deben ser ingresados | Devuelve el mensaje "El correo electrónico es requerido" |
| CP2 | Ingresar a https://www.workflix.com.ar/ingresar, solo con correo | 2 | Ingresar al sitio https://www.workflix.com.ar/ingresar, solo con correo, presionar Ingresar | Conectarse al sitio web workflix/ingresar | Correo electrónico con valor y clave sin valor | Visualizar un mensaje de que el nombre de usuario o contraseña es incorrecto | Se visualiza el mensaje "Nombre de usuario o contraseña incorrectas" | |
| CP3 | Ingresar a https://www.workflix.com.ar/ingresar, solo con clave | 3 | Ingresar al sitio https://www.workflix.com.ar/ingresar, solo con clave presionar Ingresar | Conectarse al sitio web workflix/ingresar | Corrreo electrónico sin valor y clave con valor | Visualizar un mensaje de que el nombre de usuario o contraseña es incorrecto | Se visualiza el mensaje "Nombre de usuario o contraseña incorrectas" |
| CP4 | Ingresar a https://www.workflix.com.ar/ingresar, con correo y clave no válidos | 4 | Ingresar al sitio https://www.workflix.com.ar/ingresar, con correo y clave aleatorio, presionar Ingresar | Conectarse al sitio web workflix/ingresar | Correo electrónico aleatorio y clave aleatoria | Debe mostrar un mensaje de que el nombre de usuario o la contraseña son incorrectos | Se observa el mensaje "Nombre de usuario o contraseña incorrectas"|
| CP5 | Ingresar a https://www.workflix.com.ar/ingresar, con correo y clave válidos | 5 | Ingresar al sitio https://www.workflix.com.ar/ingresar, con correo y clave correctos, presionar Ingresar | Conectarse al sitio web workflix/ingresar, contar con correo y clave válidos | Correo electrónico y clave registrados en la plataforma | Mostrar mensaje de Bienvenida a Workflix | Muestra un mensaje de Bienvenida a Workflix |

## Detalle de evidencias:

CP1:
 
![CP1](https://github.com/workflix/workflix-full/assets/99927474/54b8afee-7be3-4e6c-8b14-dd1ea899fc09)

CP2:

![CP2](https://github.com/workflix/workflix-full/assets/99927474/510a4aef-5c43-4b0f-b320-a6d4af30a5da)

CP3:

![CP3](https://github.com/workflix/workflix-full/assets/99927474/376171f4-0f3a-4720-a366-a75b4779be90)

CP4:

![CP4](https://github.com/workflix/workflix-full/assets/99927474/bf2f10d6-038f-4c6d-a905-c429b6e2d01d)

CP5:

![CP5](https://github.com/workflix/workflix-full/assets/99927474/694e471e-38e8-4c4e-91d5-a6fa7620f0b4)


## Videos de Accesibilidad


https://github.com/workflix/workflix-full/assets/99927474/f6ea82f9-2649-4125-a569-924b7d238d94


https://github.com/workflix/workflix-full/assets/99927474/d9ef5436-8307-4378-a095-390c1b90d61c

