# Estructura de carpetas 

Para la estructura de carpetas se han definido cuatro secciones.

1. Root
2. Modules
3. Shared
4. Core

Las cuatro secciones tienen definido el contenido que podrán tener para llevar una mejor organización de archivos, lo cual nos permitirá acceder a las secciones de una manera mas rápida y sencilla.


## Root
Esta sección carga el modulo principal para que nuestra aplicación de Angular pueda iniciar. El módulo raíz carga el componente raíz y todos los demás módulos. 
El módulo raíz se llama convencionalmente como 	``` AppModule``` y se crea bajo la carpeta 	```/src/app```

## Modules
En esta sección se encuentran todas los módulos sobre una funcionalidad especifica. Todos los componentes, pipes, pages y directivas que implementan la función pasan a formar parte del módulo.

Todos los componentes que pertenecen a los módulos de funcionalidad deben colocarse dentro de un directorio con el nombre del módulo. Por ejemplo ```/src/app/modules/<ModuleName>```. Al hacerlo, facilitamos la búsqueda de un componente que pertenece al módulo.

## Shared
En esta sección se encuentran todos los componentes, pipes, directivas, ets. que son compartidos por toda la aplicación. Todos estos componentes deben ir al módulo compartido.

## Core
En esta sección es la que contiene toda los servicios que se utilizaran en toda la aplicación. El módulo principal debe importarse solo en el módulo raíz. Otros módulos no deben importar los módulos principales. El ```CoreModuledebe``` crearse en la carpeta ``` /src/app/core ```carpeta.