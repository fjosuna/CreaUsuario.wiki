# Creando usuario
La solución se ha creado con la version Express del Visual Studio 2013 para la Web. Y el proyecto que inicia la aplicación sería UsuarioApp.csproj.

## Inyeccion de dependencias
Se ha usado el framework Unity (desarrollado por Microsoft) como contendor IoC

## Capas
Se han creado tres capas bien desacopladas:
* La de datos, implementada en el proyecto Usuario.CapaDatos
* La de negocio, implementada en el proyecto Usuario.CapaLogicaNegocio
* La de presentación o web, implementada en el proyecto UsuarioApp concentrando la interfaz para el usuario en la página de inicio Default.aspx


## Entity Framework
Se ha usado el gestor LocalDB (versión ligera del SqlExpress) para crear la base de datos Usuario.mdf, la cual se debe copiar en la carpeta "C:\bd" del ordenador donde se ejecute la aplicación. Aunque el fichero de base de datos se ha incluido en el proyecto, si se usara dicho fichero en la aplicación con el visual studio, éste lo bloquería y no dejaría acceder o insertar datos.

## Pruebas
Se ha creado un proyecto de pruebas unitarias con tres pruebas:
* Método TestCreaUsuarioSensibleMinusculas. Suponiendo el requisito de que el nombre del usuario debe ser sensible a minusculas/mayusculas, se comprueba que no existe el usuario x después de crear el usuario X.

* Método TestCreaUsuario. Crea el usuario y seguidamente comprueba que se haya creado realmente.

* Método TestUsuarioVacio. Comprueba que no se admite la cadena vacía como nombre de usuario.