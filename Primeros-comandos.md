# git help
Comando de git que nos permite ver una lista de todos los comandos que podemos utilizar.

* Si queremos saber a detalle sobre un comando en especifico escribimos **git help** seguido del comando a bucar

Ejemplo:
```
$ git help commit
$ git help branch
```

# git config
Comando de git que Nos permite hacer algunas configuraciones y definir parámetros en git

_**Ejemplo**_

**Identificacion de usuario**
- Para poder identificarnos con git, debemos usar los siguiente comandos

```
//Indicamos nuestro nombre de usuario de git
$ git config --global user.name "angelozohe22" 
//Indicamos nuestro email de usuario
$ git config --global user.email "cuentagit.hotmail.com"
```
Entonces le estamos diciendo a git, que cada vez que alguien haga un commit en nuestro ordenador lo va hacer con el nombre angelozohe22 y el correo cuentagit.hotmail.com

### Nota: Para poder ver las configuraciones realizadas usamos el siguiente commando

```
$ git config --global -e //con modo de escritura, para salir del modo escritura escribimos :q
$ git config --global -l //sin modo de escritura
```