# Guía de comandos básicos de Linux

He escogido este tema porque me parece importante saber utilizar la terminal de Linux. En esta guía voy a explicar algunos de los comandos más utilizados para moverse entre carpetas y trabajar con archivos. El objetivo es que cualquier persona que esté empezando pueda practicar estos comandos sin tener muchos conocimientos previos.

## Índice

- [1. Antes de empezar](#antes-de-empezar)
- [2. Comandos de Linux](#comandos-de-linux)
- [3. Pasos para practicar](#pasos-para-practicar)
- [4. Búsqueda de archivos](#búsqueda-de-archivos)
- [5. Resultado](#resultado)
- [6. Problemas frecuentes](#problemas-frecuentes)
- [7. Referencias](#referencias)

---

## Antes de empezar

Para seguir esta guía necesitamos lo siguiente:

- Un ordenador o una máquina virtual con Linux, por ejemplo Ubuntu.
- Acceso a la terminal.
- Un usuario normal con permisos para crear archivos en su carpeta personal.

En Ubuntu podemos abrir la terminal pulsando **Ctrl + Alt + T**. También podemos buscarla en el menú de aplicaciones.

## Comandos de Linux

Estos son algunos de los comandos básicos que podemos utilizar desde la terminal:

| Comando | Para qué sirve | Ejemplo |
| --- | --- | --- |
| `pwd` | Muestra la ruta actual. | `pwd` |
| `ls` | Lista los archivos y carpetas. | `ls -l` |
| `cd` | Cambia de directorio. | `cd ..` |
| `mkdir` | Crea una carpeta. | `mkdir practica` |
| `touch` | Crea un archivo vacío si no existe. | `touch notas.txt` |
| `cp` | Copia archivos. | `cp notas.txt copia.txt` |
| `mv` | Mueve o renombra archivos. | `mv copia.txt prueba.txt` |
| `rm` | Elimina archivos. | `rm -i prueba.txt` |
| `cat` | Muestra el contenido de un archivo. | `cat notas.txt` |
| `ls -a` | Muestra también los archivos ocultos. | `ls -a` |
| `head` | Muestra las primeras líneas de un archivo. | `head -n 5 notas.txt` |
| `wc` | Cuenta líneas, palabras o bytes. | `wc -l notas.txt` |
| `man` | Abre el manual de un comando. | `man ls` |

Si queremos saber qué opciones tiene un comando, podemos consultar su manual. Por ejemplo, con `man ls` podemos ver las distintas formas de listar archivos. Para salir del manual pulsamos la tecla **q**.

> **Importante:** hay que tener cuidado con el comando `rm`, ya que los archivos eliminados normalmente no van a la papelera.

## Pasos para practicar

### Crear una carpeta

1. Abre la terminal.
2. Entra en tu carpeta personal con `cd ~`.
3. Crea una carpeta llamada `practica` (que no exista previamente) y entra en ella.

```bash
cd ~
mkdir practica
cd practica
```

### Crear y copiar un archivo

Ahora vamos a crear un archivo de texto, escribir un mensaje y hacer una copia del archivo.

```bash
touch notas.txt
echo "Hola Linux" > notas.txt
cp notas.txt copia.txt
```

## Búsqueda de archivos

Si no sabemos dónde hemos guardado un archivo, podemos utilizar el comando `find`. También podemos utilizar `grep` para buscar palabras dentro de un archivo.

Desde la carpeta `practica` podemos probar estos dos comandos:

```bash
find . -name "notas.txt"
grep "Hola" notas.txt
```

El primer comando busca el archivo `notas.txt` en la carpeta actual y sus subcarpetas. El segundo muestra las líneas de `notas.txt` que contienen la palabra «Hola».

## Resultado

Para comprobar que todo ha salido bien, ejecutamos estos comandos:

```bash
pwd
ls
cat notas.txt
```

Deberían aparecer la ruta de la carpeta `practica`, los dos archivos y el mensaje «Hola Linux», como en el siguiente ejemplo:

![Ejemplo del resultado de los comandos en la terminal](imagenes/terminal.png)

*Figura 1. Ejemplo ilustrativo de la terminal de Linux.*

## Problemas frecuentes

- **No such file or directory:** comprueba el nombre del archivo o la carpeta y la ruta con `pwd`.
- **Permission denied:** comprueba que estás trabajando en una carpeta donde tienes permisos.
- **File exists:** si la carpeta de práctica ya existe, elige otro nombre y úsalo también al ejecutar `cd`.
- **Command not found:** revisa que has escrito bien el comando y que está instalado.

### Consejos para evitar errores

- Linux distingue entre mayúsculas y minúsculas, por lo que `Notas.txt` y `notas.txt` son nombres diferentes.
- Si el nombre de un archivo contiene espacios, escríbelo entre comillas, por ejemplo `cat "mis notas.txt"`.
- Antes de borrar un archivo, revisa la carpeta actual con `pwd` y comprueba su nombre con `ls`. Es mejor utilizar `rm -i` para que pida confirmación.

## Referencias

Para aprender más comandos, se puede consultar la [guía oficial de Ubuntu sobre la terminal](https://ubuntu.com/desktop/docs/en/latest/tutorial/the-linux-command-line-for-beginners/).

## Información del proyecto

Esta documentación se ha elaborado utilizando Markdown.

El control de versiones se realiza mediante Git
y el repositorio remoto se encuentra alojado en GitHub.
