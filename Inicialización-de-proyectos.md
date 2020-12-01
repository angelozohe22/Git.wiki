# git init

Comando de git que nos permite crear un repositorio local.

Dentro del carpeta de referencia se nos creará un archivo oculto .git en donde se guardá todas 
las configuraciones de git en la cual NO DEBEMOS MODIFICAR NADA.

```sh
$ git init
```

# git status
Comando de git que nos permite ver los estados de aquellos archivos modificados o 
creados o no salvados dentro de la carpeta .git 

**_Stage_**: Lugar o escenario donde podemos confirmar los archivos y/o carpetas que conformarán 
nuestra carpeta de salvado.

### Nota
Si queremos ver los cambios y archivos que se agregaron o no de una forma más reducida, podemos usar los siguientes comandos:
```sh
$ git status -s    //Muestra estados de cambios
$ git status -s -b //Muestra estados de cambios más la rama en donde estamos
```
_**Ojo**_: Cuando creamos el repositorio local por primera vez todos los archivos que contenga el 
lugar de trabajo se mostrarán como no registrados.

# git add

Comando de git que nos permite agregar uno o varios archivos a la lista de todos aquellos 
archivos que estan listos para ser guardados dentro del stage (lugar de trabajo) como punto 
histórico en el repositorio local.

**Algunas formas de poder agregar archivos al stage son** : 
```sh
$ git add "*.txt"    //Agrega todos los archivos con extensión .txt de todo el proyecto

$ git add README.md  //Agregar un archivo en especifico

$ git add *.png*     //Agrega todos los archivos que tengan extensión .png*

$ git add css*       //Agrega toda la carpeta css*

$ git add pdfs/*.pdf //De la carpeta pdfs, solo agregará los archivos con extensión .pdf
```
**Para agregar todos los archivos al stage en una sola linea, podemos usar lo siguiente**:

* **Los 3 hacen la misma función**
```sh
$ git add .
$ git add -A
$ git add --all
```
### Nota
Una vez que agregamos todos los cambios, ahora podemos comprobar que se hayan registrado 
usando el comando **git status**

# git reset

Comando de git que nos permite remover del stage aquellos archivos que no queremos seguir con git.

De la mismas formas de agregar archivos, podemos usar con git reset, ejemplo: 
```sh
- git reset *.xml //Remueve del add todos los archivos que tenga extensión .xml
```
    
# git commit
Comando de git que nos permite confirmar los cambios de todos los archivos encontrados 
en el stage como punto histórico.
```sh
- git commit -m "first commit" //Debemos colocar un nombre clave que refleje qué cambios se realizo en ese commit
```

### Nota
Si volvemos a usar el comando **git status**, podremos observar que ya no hay 
ningún archivo en el stage, debido a que las modificaciones ya fueron registradas con el commit.

# git log
Comando de git que permite ver la lista de commits que se han realizado,
desde el más reciente hasta el más antiguo en ese orden.

**Algunas formas de ver la lista de commits son** :
```sh
$ git log //Muestra hashcode extendido, detalles de cada commit como fecha y hora, autor, etc

$ git log --oneline //Muestra el hashcode reducido y nombre clave de cada commit

$ git log --oneline --decorate --all --graph //Ordena los commits deacuerdo a ramas, más decorado
```

# Resumen

**Para poder iniciar un proyecto con git**:

```sh
$ git init //Creamos un repositorio local.

$ git status //Verificamos aquellos archivos no registrados en el stage.

$ git add --all // Añadimos todos los archivos al stage.

    * Adicional: Para verificar que todos los archivos fueron añadidos al stage usamos git status

$ git commit -m "mensaje" //Registramos un punto histórico.

$ git log //Verificamos el commit generado.

```
# Adicional:

## Diferencia entre - y --

### **-**
Nos indica que lo siguiente que se escribirá será una letra
```sh
$ git status -s
$ git status -s -b
```
* También podemos colocar las iniciales de cada comando
```sh
$ git status -sb
```

### **--**
Nos indica que lo siguiente que se escribirá será una palabra
```sh
$ git log --oneline
```
## Alias

Nos permite acceder de una manera mucho más rápido a comando largos y complejos de escribir

¿*Cómo crear?*
git config --global alias.(aqui iría la letra o palabra con la cual queremos acceder al comando) "Aqui va el comando"

```sh
$ git config --global alias.lg "log --oneline --decorate --all --graph"

    * Ahora podemos usar el comando git lg

$ git config --global alias.s "-s -b"

    * Ahora podemos usar el comando git s
```