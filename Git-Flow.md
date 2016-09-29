## Repo usage

*No pushear directamente al branch master*

Consideramos **develop** como nuestro branch principal donde se ven reflejados los cambios para la próxima _release_. Es nuestra "rama de integración".

Cuando el código en **develop** está estable y listo para generar una nueva _release_ se lo mergea contra el branch **master** y se realiza el tag con el número de versión.
 
Seguimos el siguiente branching model:
![alt tag](http://nvie.com/img/git-model@2x.png)

Para más detalle:
http://nvie.com/posts/a-successful-git-branching-model/
