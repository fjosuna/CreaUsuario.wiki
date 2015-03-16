# Creando usuario
La solución se ha creado con la version Express del Visual Studio 2013 para la Web

## Capas
Se han creado tres capas, la de datos (proyecto Usuario.CapaDatos), la de negocio (proyecto Usuario.CapaLogicaNegocio) y la de web que para no complicarlo mucho se concentraría en la pagina de inicio Default.aspx

## Inyeccion de dependencias
Se ha usado el framework Unity (desarrollado por Microsoft) como contendor IoC

## Pruebas
Se ha creado un proyecto de pruebas unitarias con dos pruebas:
* Método TestCreaUsuarioSensibleMinusculas. Suponiendo el requisito de que el nombre del usuario debe ser sensible a minusculas/mayusculas, se comprueba que no existe el usuario x despues de crear el usuario X.

* Método TestCreaUsuario. Crea el usuario y seguidamente comprueba que se haya creado realmente.

## Entity Framework
Se ha usado el gestor LocalDB (versión ligera del SqlExpress) para crear la base de datos Usuario.mdf, la cual se debe copiar en la carpeta C:\bd del ordenador donde se ejecute la aplicacion. Aunque el fichero de base de datos se ha incluido en el proyecto, si se usara dicho fichero en la aplicación con el visual studio, éste lo bloquería y no dejaría acceder o insertar datos.