## git help

**Definición**: Nos da detalles de todos los comandos que podemos usar con git

- Si queremos saber detalles de un comando en especifico escribimos asi git help "command's name" (sin comillas)

    Ejemplo:

    - git help commit

    - git help branch

## git config

Definición: Nos permite hacer algunas configuraciones y definir parámetros en git

Uso: Identificacion de usuario

- Para poder identificarnos con git, debemos usar el sgt comando: git config

    * git config --global [user.name](http://user.name/) "angelozohe22" //Indicamos aqui nuestro nombre de usuario
    * git config --global user.email ["luis_angelo21@hotmail.com](mailto:%22luis_angelo21@hotmail.com)" //Indicamos aqui nuestro email de usuario

Entonces le estamos diciendo a git, que cada vez que alguien haga un commit en esta maquina lo va hacer con el nombre angelozohe22 y el correo [luis_angelo21@hotmail.com](mailto:luis_angelo21@hotmail.com)

*Nota: Para poder ver las configuraciones realizadas usamos el siguiente commando:

- git config --global -e //con modo de escritura, para salir de ahi escribimos :q
- git config --global -l //sin modo de escritura