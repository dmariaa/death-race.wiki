### Flujo básico de trabajo basado en Git-Flow

1.- Descargar el repositorio (solo la primera vez, para tener el repositorio)

```console
> git clone git@github.com:dmariaa/death-race.git
```

2.- Crear una rama para la nueva funcionalidad partiendo de la ULTIMA rama master

```console
> git pull origin master
> git checkout -b nombre-nueva-funcionalidad master
```

3.- Hacer los cambios que se precisen para crear/modificar la funcionalidad.

4.- PROBAR!!! los cambios

5.- Subir la rama al servidor

```console
> git push origin nombre-nueva-funcionalidad
```

6.- Crear un pull request (esto se hace desde el propio GitHub). ¡¡El jefe de proyecto (david) es el encargado de pasar la nueva funcionalidad a la rama master!!!

7.- Borrar la rama local, ya no es necesaria

```console
> git checkout master
> git branch -d nombre-nueva-funcionalidad
```

Para añadir nuevas funcionalidades, lo mismo evitando el 1.-