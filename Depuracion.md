### Configuración de la depuración de PHP
1. Navegador (Firefox ó Chrome)
    - Agregar el plugin **Xdebug Helper** de **BrianGilbert_**
    - Verificar su instalación

    ![Xdebug Helper](images/xdebug-helper.png)
2. Abrir el proyecto inicial con Visual Studio Code y mostrar el archivo `index.php`.
3. Ir al bloque de depuración

![Depuracion](images/vscode-debug-01.png)

4. Seleccionar el tipo de depuración a utilizar en este caso PHP

![Depuracion](images/vscode-debug-02.png)

5. PHP Debug creará la carpeta `.vscode` en la raíz del proyecto y solo es para uso local, dentro de este directorio encontraremos el archivo `launch.json` al cual debemos agregar las siguientes líneas:

![Depuracion](images/vscode-debug-03.png)

6. Habilitar la depuración en el navegador desde el plugin **Xdebug Helper**
7. Agregar un punto de interrupción en el código de `index.php` e iniciar la depuración desde Visual Studio Code.
8. Probar que haya comunicación entre el depurador y el navegador.