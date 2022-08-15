Para clonar un repositorio realizamos los siguientes pasos:
1. Debemos crear una carpeta donde queramos que se guarde el mismo. 
2. Dentro de la carpeta, con botón derecho abrimos la consola de Github. 
        
![Consola_GitHUB](https://user-images.githubusercontent.com/95256197/184732775-2d12aa2c-9a6e-4e92-ac73-b50af78b283e.png)

3. Ejecutamos el primer comando: 
* Para clonar cualquier repositorio debemos usar el comando git clone seguido de la URL del repositorio. 
La URL del repositorio la obtenemos y copiamos en la opción code del mismo. 
![copiar URL](https://user-images.githubusercontent.com/95256197/184732489-f28c500a-97bc-4759-97d8-0ad75ee50af6.png)

 Una vez escrito el comando con la URL en la consola damos a enter y se procede a la copia en nuestra computadora
     ![git_clone](https://user-images.githubusercontent.com/95256197/184732927-a9415200-47d3-400d-995e-59c4113e8058.png)

* Luego de realizar todos los cambios necesarios debemos siempre subirlos al repositorio. Para ello existen también comandos específicos.

Debemos ubicarnos en la carpeta donde está la o las modificaciones. Allí nuevamente abrir la consola de GitHub y con el comando git status podemos observar dichas modificaciones

Para agregar las modificaciones : git add + el nombre y la extensión de la modificación. Esto es para agregar de a una a la vez. 

           
  ![git_add](https://user-images.githubusercontent.com/95256197/184733343-ca3ffeb0-116f-47e2-8dcb-f33165842117.png)


En cambio si quisiéramos agregar TODAS las modificaciones se utiliza el comando "git add . ".
* Inmediatamente se debe hacer la confirmación y subida al repositorio:
Con git commit - m confirmamos la modificación y añadimos seguido de la letra m entre comillas un mensaje para saber que se a cambiado o agregado. Esto es necesario para el CONTROL de versiones. 

    ![git_commit](https://user-images.githubusercontent.com/95256197/184728434-93c35e84-f3de-4680-8f8b-8f5f58949b26.png)

* Por último con el comando git push subimos al repositorio las nuevas modificaciones
    ![git_push](https://user-images.githubusercontent.com/95256197/184730387-4458af34-891b-4c39-83b9-5a13355ad4a6.png)

                                         Podemos ver la modificación subida correctamente al repositorio

![Modif  cargada](https://user-images.githubusercontent.com/95256197/184734285-e9a41fae-8eb0-4104-8fa0-960a90987be0.png)


