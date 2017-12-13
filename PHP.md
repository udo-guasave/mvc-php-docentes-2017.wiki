### Configuración del servidor de aplicaciones (PHP)
1. Variable de entorno
    - Agregar la ruta `c:\xampp\php` a la variable de entorno `PATH` de usuario o de sistema.
    - Probar que PHP pueda ser ejecutado desde la terminal
    ```bash
    php --version
    
    PHP 5.6.31 (cli) (built: Jul 10 2017 07:55:18)
    Copyright (c) 1997-2016 The PHP Group
    ```
2. Habilitar módulo de depuración XDebug
    - Abrir archivo `c:\xampp\php\php.ini`
    - Agregar al final las siguientes instrucciones:
    ```
    zend_extension = "c:\\xampp\\php\\ext\\php_xdebug.dll"

    [XDebug]
    xdebug.remote_enable = true
    xdebug.remote_autostart = 1
    xdebug.remote_host = 127.0.0.1
    xdebug.remote_port = 9000
    xdebug.idekey = VSCODE
    ```
    - Probar que PHP cargó el módulo de depuración desde la terminal
    ```bash
    php --version
    
    PHP 5.6.31 (cli) (built: Jul 10 2017 07:55:18)
    Copyright (c) 1997-2016 The PHP Group
    Zend Engine v2.6.0, Copyright (c) 1998-2016 Zend Technologies
        with Xdebug v2.2.5, Copyright (c) 2002-2014, by Derick Rethans
    ```