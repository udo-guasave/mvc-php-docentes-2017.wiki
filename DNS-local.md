### Configurar DNS local
Editar el archivo hosts del sistema operativo para agregar el uso del dominio `phpmvc.dev` y redirigirlo a la IP `127.0.0.1`

1. Abrir el editor de texto con privilegios de administrador.
2. Abrir archivo:
```
    c:\windows\system32\drivers\etc\hosts
````
3. Agregar las siguientes líneas al final:
```
    127.0.0.1 phpmvc.dev
    127.0.0.1 www.phpmvc.dev
```