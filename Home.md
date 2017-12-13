# Curso de PHP - Patrón MVC _Modelo Vista Controlador_

**El Modelo:** Es la representación de la información con la cual el sistema opera, por lo tanto gestiona todos los accesos a dicha información, tanto consultas como actualizaciones, implementando también los privilegios de acceso que se hayan descrito en las especificaciones de la aplicación. Envía a la 'vista' aquella parte de la información que en cada momento se le solicita para que sea mostrada. Las peticiones de acceso o manipulación de información llegan al 'modelo' a través del 'controlador'.

**El Controlador:** Responde a eventos e invoca peticiones al 'modelo' cuando se hace alguna solicitud sobre la información. También puede enviar comandos a su 'vista' asociada si se solicita un cambio en la forma en que se presenta el 'modelo', por tanto se podría decir que el 'controlador' hace de intermediario entre la 'vista' y el 'modelo'.

**La Vista:** Presenta el 'modelo' en un formato adecuado para interactuar, por tanto requiere de dicho 'modelo' la información que debe representar como salida.

## Diagrama MVC
![MVC](images/mvc-diagram-es.png)

> [Bibliografía: Wikipedia](https://es.wikipedia.org/wiki/Modelo-vista-controlador)