# TensorFlow
Esta sección se enfoca en algunos *tips* para mejorar la experiencia de usuario trabajando con `TensorFlow`. Desde la versión 2.11 TensorFlow dejó de dar soporte nativo para GPU en Windows (al momento de escribir este documento va en la versión 2.22), dejando como opciones principalmente Linux y WSL; este último (WSL) es un subsistema de Windows que permite instalar ciertas distribuciones de Linux.
Las instrucciones que a continuación se describen fueron probadas utilizando *__WSL__* con Ubuntu en *__Windows 11 Pro__*.

## WSL (Windows Subsystem for Linux)
WSL es una característica de Windows que permite ejecutar una distribución de Linux directamente en PC sin la necesidad de hacer *dual-booting* o instalar algún manejador de máquinas virtuales adicional. Más información se puede encontrar en el sitio oficial [WSL](https://developer.microsoft.com/en-us/windows/wsl).

### **Instalando WSL**  
Para verificar si se tiene instalado WSL, abra la terminal y ejecute el siguiente comando:  
> `wsl --list`

El comando anterior va a desplegar una lista de las distribuciones que se tengan instaladas en WSL. En el caso de no tener WSL instalado o que no se muestre ninguna distribución de Linux instalada, el siguiente comando va a instalar WSL con __Ubuntu__ por defecto:  
> `wsl ‑‑install`

En el evento de que el comando anterior resulte en algún error, abrir una terminal en modo Administrador y ejecutarlo nuevamente. Una vez el proceso de instalación haya termninado correctamente, se puede verificar nuevamente con `wsl --list` y como resultado se debería mostrar Ubuntu en la lista de distribuciones disponibles.

### **Ejecutando Ubuntu en WSL**  
Para ejecutar Ubuntu en WSL, en la terminal ejecutar el siguiente comando: `wsl -d Ubuntu`. Con esto, se mostrará la terminal de Ubuntu. Es importante actualizar los paquetes de Ubuntu, para tal efecto, ejecutar el siguiente comando estando en la terminal de Ubuntu:  
> `sudo apt update && sudo apt upgrade -y`

Lo anterior cubre los aspectos básicos de instalación y ejecución de Ubuntu en WSL. Al ser una máquina virtual ligera que se ejecuta en Windows, es de mucha utilidad saber exactamente cómo acceder al directorio raíz de Ubuntu o en general de cualquier otra distribución de Linux instalada en WSL. Para tal efecto, abrir un Explorador de Archivos de Windows, y en la barra de direcciones ejecutar __\\\wsl$__ o __\\\wsl.localhost__; esto nos llevará directamente al directorio donde se encuentran las distribuciones instaladas en sus respectivos directorios.  

## TensorFlow en WSL  
*NOTA: La literatura recomienda por temas de optimización crear una carpeta dedicada en el directorio raíz del usuario de Ubuntu. Esto se puede lograr abriendo una ventana de Explorador de Windows y navegando directamente al directorio raíz del usuario, como se muestra a continuación:*  
> Ejemplo: \\\wsl$\Ubuntu\home\nombreusuario\  

*dentro de este directorio, crear una carpeta donde se podrán guardar los distintos entornos virtuales que se necesiten. En este caso se creará la carpeta `proyectos`, por lo que al final se tendrá una ruta como la siguiente:*  
> \\\wsl$\Ubuntu\home\nombreusuario\proyectos  

*ahora para navegar a esta ruta desde la terminal de Ubuntu, simplemente se ejecuta `cd ~/proyectos`.*  

Una vez instalado Ubuntu en WSL, instalar TensorFlow es muy sencillo. Basta con seguir las instrucciones del sitio oficial. Para esto, es recomendable crear primeramente un entorno virtual de python, por lo que en la terminal estando dentro del directorio *proyectos* ejecutamos los siguientes comandos:  
> `python3 -m venv myapp`  
> `cd myapp`  
> `source bin/activate`

A continuación, para instalar TensorFlow con soporte para GPU:  
> `pip install --upgrade pip`  
> `pip install tensorflow[and-cuda]`

### TensorFlow y sus temidos *Warnings*  
Ejecutar TensorFlow en WSL, Linux, o OSX suele resultar enfadoso debido a la cantidad de *Warnings* que arroja en consola. Y al equipo de TensorFlow parece no importarle, ya que en su misma documentación oficial ponen resultados que son difíciles de leer ya que incluyen estos *Warnings*. Tan solo un `import tensorflow as tf` en python puede llenar nuestra consola de varios warnings.  
El problema con estos es que no son tan sistemáticos para mostrarse, suelen aparecer a veces incluso en medio de algún proceso iterativo, lo que dificulta demasiado analizar las salidas de nuestro código.  

Una de las 'soluciones' más comúnes que uno encuentra en Internet es lo siguiente:  
> `import os`  
> `os.environ['TF_CPP_MIN_LOG_LEVEL'] = '3'`  
> 
> `import tensorflow as tf`

lo anterior que puede 'funcionar' parcialmente, ya que muchos de los *warnings* ocurren fuera del foco de la bandera TF_CPP_MIN_LOG_LEVEL. Una solución mas 'estable' es hacer uso del archivo de configuración de linux `.bashrc` que se encuentra en el directorio raíz del usuario. En este archivo se va a definir un alias para python de tal forma que, con ayuda de `grep`, se van a definir filtros para redireccionar estos *warnings* de TensorFlow. A continuación el procedimiento:  

Para editar el archivo *.bashrc* que se encuentra en el directorio raíz del usuario (\\\wsl$\Ubuntu\home\nombreusuario\), en la terminal ejecutar:  
> `nano ~/.bashrc`  

al final del archivo incluir la siguiente linea:  
> `alias python="python 2> >(grep -v -E 'absl::InitializeLog|gpu_device.cc|oneDNN|onednn|cuDNN|cudnn|This TensorFlow binary|AVX2 AVX_VNNI FMA|XLA service|StreamExecutor|MLIR|ptxas|local_xla|TF_FORCE_GPU_ALLOW_GROWTH' >&2)"`  

Para guardar los cambios, presionar `Crtl + O`. Para salir del editor nano, presionar `Ctrl + X`.  
Explicación del procedimiento:  
- Primeramente `alias python="python..."` sobreescribe el comando *python* por defecto. En este caso, para mantener el comando tal cual simplemente se definió "python=python...", lo que nos permite seguir ejecutando los scripts desde consola con *python mi_script.py*. Sin embargo, se pudiera definir un alias más corto, por ejemplo: `alias py="python..."` sustituye el comando *python* por el comando *py*, por lo que para ejecutar un script desde consola ahora se haría como *py mi_script.py*.  
- La instrucción `2>` básicamente sigue procesando errores, logs, warnings, etc. pero los redirecciona por un canal de datos diferente de manera que no se muestren en la terminal.  
- `>(grep -v - E ...)` busca los logs y warnings utilizando expresiones regulares. Se usa para eliminar las lineas que contienen palabras clave o frases. Es aquí donde se deben incluir palabras o frases contenidas en los *warnings* que se desean ocultar de la pantalla. Estas palabras o frases deben ir separadas por barras "|", por ejemplo con `gpu_device.cc|oneDNN` se indica que no se muestre en la terminal cualquier warning que contenga _gpu_device.cnn_ o _oneDNN_.  
- Por último, la instrucción `>&2` permite que se sigan mostrando errores o warnings en la terminal que no fueron incluídos en el grep. Por lo que errores de código python seguirán mostrándose en la terminal.
