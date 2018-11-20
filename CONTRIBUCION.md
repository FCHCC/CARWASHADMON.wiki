### Si quieres contribuir en este proyecto debes seguir los siguientes pasos:

1.-  Haz un fork de este repositorio (Hacer click en el boton que dice fork) y hacer clic en _fork to_ (nombre de tu cuenta de github)

2.- Clonas el repositorio en tu cuenta local 
$ git clone (url del repositorio)

3.- Crea un branch donde agregas el nuevo cambio.
$ git checkout -b nuevo-cambio

4.- Haz los cambios necesarios en el proyecto.

5.- Agrega los cambios al repositorio: 
$ git add .

6.- Haz commit de los cambios describiendo lo que realizaste de forma breve.
$ git commit -m 'cambios realizados'

7.- Cuando termines de agregar los cambios haz push al repositorio.
$ git push origin nuevos-cambios:nuevos-cambios 
con este comando estas sincronizando tu branch local a un branch con el mismo nombre en github.

El push estará en el repositorio, como es nuevo, se crea un nuevo branch en el repositorio remoto con tus cambios

9.- HaZ un pull request haciendo clic en un boton que dice _Pull Request_, cuando hagas clic mostrará una pantalla. En ella escribe los cambios que hiciste y por qué debería ser agregado. 

El dueño del repositorio se encargará de aceptar tus cambios y agregarlo al proyecto. 