# TensorFlow
Esta sección se enfoca en algunos *tips* para mejorar la experiencia de usuario trabajando con `TensorFlow`. Desde la versión 2.11 TensorFlow dejó de dar soporte nativo para GPU en Windows (al momento de escribir este documento va en la versión 2.22), dejando como opciones principalmente Linux y WSL; este último (WSL) es un subsistema de Windows que permite instalar ciertas distribuciones de Linux.
Las instrucciones que a continuación se describen fueron probadas utilizando *__WSL__* con Ubuntu en *__Windows 11 Pro__*.

## WSL (Windows Subsystem for Linux)
WSL es una característica de Windows que permite ejecutar una distribución de Linux directamente en PC sin la necesidad de hacer *dual-booting* o instalar algún manejador de máquinas virtuales adicional. Más información se puede encontrar en el sitio oficial [WSL](https://developer.microsoft.com/en-us/windows/wsl).

### **Instalando WSL**  
Para verificar si se tiene instalado WSL, abra la términal y ejecute el siguiente comando:  
> `wsl --list`

El comando anterior va a desplegar una lista de las distribuciones que se tengan instaladas en WSL. En el caso de no tener alguna distribución de Linux instalada en WSL, el siguiente comando va a instalar por defecto __Ubuntu__:  
> `wsl ‑‑install`

Una vez el proceso de instalación haya termninado correctamente, se puede verificar nuevamente con `wsl --list` y como resultado se debería mostrar Ubuntu en la lista de distribuciones disponibles.

### **Ejecutando Ubuntu en WSL**  
Para ejecutar Ubuntu en WSL, en la términal ejecutar el siguiente comando: `wsl -d Ubuntu`. Con esto, se mostrará la términal de Ubuntu. Es importante actualizar los paquetes de Ubuntu, para tal efecto, ejecutar el siguiente comando estando en la términal de Ubuntu:  
> `sudo apt update && sudo apt upgrade -y`

