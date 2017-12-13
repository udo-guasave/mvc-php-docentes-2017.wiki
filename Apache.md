### Configuración de servidor web (httpd)
1. Puertos
    - Abrir archivo `c:\xampp\apache\conf\httpd.conf`
    - Ubicar la línea con la instrucción `Listen 80` y cambiar por el puerto requerido en caso de estar ocupado el 80
2. Probar en el navegador que apache este funcionando [`http://localhost`](http://localhost)

![localhost](images/localhost.png)

3. Inclusión de Virtual Hosts
    - Abrir archivo `c:\xampp\apache\conf\httpd.conf`
    - Ubicar la línea con el contenido `Include c:\xampp\apache\conf\extra\httpd-vhosts.conf`
    - Verificar que este descomentada la línea (que no inicie con #) y descomentar en caso de ser necesario
4. Virtual Host
    - Abrir archivo `c:\xampp\apache\conf\extra\httpd-vhosts.conf`
    - Agregar al final la siguiente configuración:
```
    <VirtualHost 127.0.0.1:80>
        ServerAdmin tu.correo@udo.mx
        ServerName phpmvc.dev
        ServerAlias www.phpmvc.dev
        DocumentRoot "c:\\xampp\\htdocs\\phpmvc"
        ErrorLog "c:\\xampp\\apache\\logs\\phpmvc.dev-error.log"
        CustomLog "c:\\xampp\\apache\\logs\\phpmvc.dev-access.log" common
        <Directory />
            Require all granted
            Options Indexes FollowSymLinks Includes ExecCGI
            AllowOverride none
        </Directory>
    </VirtualHost>
```

> Después de cada cambio en la configuración de apache es necesario reiniciar el servicio para que tome en cuenta los cambios. Se recomienda utilizar el XAMPP Panel Control para iniciar, detener y/o reiniciar servicios de XAMPP.

![XAMPP Panel Control](images/xampp-control-panel-running.jpg)

5. Probar en el navegador que el sitio virtual funcione [`http://phpmvc.dev`](http://phpmvc.dev) ó [`http://www.phpmvc.dev`](http://www.phpmvc.dev)

![localhost](images/phpmvc.png)
