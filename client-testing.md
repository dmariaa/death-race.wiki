# Como usar el servidor http server para probar el cliente del videojuego

Instrucciones de instalación: 

1.- Si no está instalado, instalar en el sistema nodejs y npm.

https://nodejs.org/en/download/

2.- Instalar de forma global http-server

```
npm install -g http-server
```

3.- Clonar el proyecto death-race.

```
git clone https://github.com/dmariaa/death-race.git
```

Una vez instalado, para servir la aplicación cliente desde el directorio del proyecto:

```shell-script
cd death-race
http-server client
```

lo que debería generar una salida como esta:

![Captura de pantalla 2019-09-28 a las 8 36 28](https://user-images.githubusercontent.com/5584976/65812743-ee0dc000-e1cb-11e9-83b4-6192e4e6496e.png)

A partir de aquí, ya se puede ver el proyecto cliente en cualquiera de las URLs propuestas.

```
Por ejemplo:
http://127.0.0.1:8080/index.html
```
