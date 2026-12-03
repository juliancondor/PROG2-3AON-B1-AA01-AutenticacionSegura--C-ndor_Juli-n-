# PROG2-3AON-B1-AA01-AutenticacionSegura--C-ndor_Juli-n-
AA01 – Módulo integral de autenticación y seguridad

MecaAuto AA01 - Módulo integral de autenticación y seguridad

Nombre del Estudiante: Julián Cóndor

El siguiente archivo tiene como objetivo informar sobre el proyecto de la mecánica automotriz
desarrollado con ASP.NET Core MVC, .NET 10 y SQL Server. En el mismo se utiliza una arquitectura
de 3 capas las cuales son presentación, negocio y datos. Y así informar sobre las
instrucciones de ejecución, usuarios de prueba y configuración sin secretos.

ESTRUCTURA DEL PROYECTO:
Se definieron entonces las carpetas de:
Controller: recibe las solicitudes y coordina las vistas con los servicios.
Models: contiene el modelo de usuario.
ViewModels: contiene datos y validaciones de formularios.
Services: contiene operaciones de negocio de usuarios y administración.
Data: contiene el contexto de base de datos y la creación de roles.
Views: contiene las páginas Razor.

Funcionalidades del Proyecto:
Se siguieron las pautas del archivo guía en el que nos decía que debía tener el sistema. Se cumplen
todas las expectativas del Registro de cuenta, Inicio y cierre de sesión, Contraseñas seguras, 
protecciones básicas, etc.

Ejecución:
Para la ejecución del proyecto se necesita tener el Visual Code Community 2026, el SQL Server Express, 
SDK DE .NET 10, y el entorno de manejo de SQL Server.

Se descarga del repositorio los archivos subidos, y cargar con los aplicativos.
Es necesario revisar la cadena de conexión en appsettings.json y configurar el
servidor SQL local y la base MecaAutoAA01.

Configurar los datos del administrador inicial con User Secrets.
Desde la carpeta del proyecto ejecutar:

dotnet user-secrets set "AdminInicial:Nombre" "Administrador MecaAuto"
dotnet user-secrets set "AdminInicial:Correo" "admin@mecaauto.local"
dotnet user-secrets set "AdminInicial:Clave" "CAMBIAR-POR-UNA-CLAVE-LOCAL"

Y aplicar las migraciones desde la Consola del Administrador de
paquetes de Visual Studio con el comando:

Update-Database

Finalmente ejecute con F5 el proyecto.

Para la cuenta cliente ingresar en: https://localhost/(puertoasignado)/Cuenta/Registro
y Para la cuenta admin ingresar en: https://localhost/(puertoasignado)/Admin/Usuarios

Haga las comprobaciones necesarias, tanto de la creación de una cuenta, como el cierre, como el
ingreso de un cliente en un apartado admin (debería salir un acceso denegado), etc.

La base de datos es MecaAutoAA01.sql, contiene todo el proyecto, si es necesario revíselo.

VIDEO:
https://institutocordillera-my.sharepoint.com/:v:/g/personal/julian_condor_parreno_estudiantes_cordillera_edu_ec/IQBJI7tDyjjaR5VFU4tWOahsASh0FO-N0v_SN5vuxB1oxzM?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=yF2hvm
