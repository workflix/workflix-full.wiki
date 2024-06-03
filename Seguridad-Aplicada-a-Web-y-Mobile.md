## **Seguridad Aplicada a Web y Mobile**

  Para garantizar la seguridad en nuestro proyecto, tanto en la versión web como en la móvil, implementamos varias medidas. Una de las principales es la gestión de roles desde el backend con Spring Boot.
También, en el backend, cuando recibimos la contraseña del usuario, esta se hashea utilizando algoritmos seguros, lo que garantiza que no pueda ser leída en texto plano desde la base de datos.

  Hemos separado las funciones y la autorización en diferentes partes de nuestra aplicación mediante roles bien definidos: usuario cliente, usuario profesional y administrador, cada uno con acceso a diferentes funcionalidades.

  En la versión web, utilizamos AuthGuard en Angular para gestionar los roles de usuario. Esto nos permite autorizar o prohibir el acceso a diferentes rutas basándonos en el rol del usuario. Para el control de sesiones en la web, utilizamos BehaviorSubject.

  En la versión móvil, realizamos validaciones en las activities para ocultar o mostrar funcionalidades y vistas según el rol del usuario. Por otro lado, usamos SharedPreferences para manejar el control de sesiones.

  Además de las medidas mencionadas, podríamos considerar implementar las siguientes:

* **Control de sesiones avanzado:** Implementar mecanismos adicionales para detectar y manejar sesiones inactivas o múltiples sesiones desde ubicaciones sospechosas.
* **Registros de auditoría:** Mantener registros detallados de todas las acciones realizadas por los usuarios, especialmente las que involucran datos sensibles o cambios en la configuración.
* **Monitoreo y alertas de seguridad:** Implementar herramientas que detecten y alerten sobre comportamientos sospechosos o intentos de intrusión.
* **Encriptación de datos sensibles:** Además de hashear contraseñas, encriptar otros datos sensibles tanto en tránsito como en reposo.

### **Imágenes:**

**Base de Datos con Contraseña Encriptada**

![image](https://github.com/workflix/workflix-full/assets/106571110/c4b725fe-48a7-48e4-81e4-a2952bb9b264)

**Base de Datos con columna tipo_usuario**

![image](https://github.com/workflix/workflix-full/assets/106571110/8fc011d7-ba77-4af6-9779-abbe23769239)

**Utilización de AuthGuard en Angular - Web**

![image](https://github.com/workflix/workflix-full/assets/106571110/3fdc291e-4164-4060-ae68-a7dd8191cfc3)

**Control de sesión con BehaviorSubject en Angular - Web**

![image](https://github.com/workflix/workflix-full/assets/106571110/2e03791c-4780-4777-b454-139755a1feb6)

**Utilización de SharedPreferences en Login - Móvil**

![image](https://github.com/workflix/workflix-full/assets/106571110/5bb51dc1-89b8-4d03-8b74-962347b7ec44)

![image](https://github.com/workflix/workflix-full/assets/106571110/bb07ba6b-9dcc-414c-9dae-5674741edae5)

**Utilización de SharedPreferences en Barra Menu - Móvil**

![image](https://github.com/workflix/workflix-full/assets/106571110/ce880249-9cd3-46c2-b4c5-1880d95034e0)
