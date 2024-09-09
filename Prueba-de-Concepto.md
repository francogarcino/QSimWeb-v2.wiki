# Casos de uso

![image](https://github.com/user-attachments/assets/68ea2ace-2642-4c6e-8d6f-5cba03a03535)

## Ver reflejado el efecto del MUL
- Un usuario escribe un programa que incluya un MUL en el simulador.
- El usuario ejecuta el programa.
- El simulador cambia el estado del registro `R7` a un valor igual o distinto de cero según el caso.

## Tener la totalidad de los registros generales
- Un usuario escribe un programa que usa los 8 registros generales de la maquina Q
- El simulador le dispone los 8 registros independientemente de la configuración

## Tener todas las instrucciones
- Un usuario quiere escribir un programa en Q
- El simulador le dispone todas las instrucciones para evitar configuraciones sin sentido

# Diagrama de arquitectura:

![image](https://github.com/user-attachments/assets/1643ebe6-34ac-41f6-90dd-0995b10c0412)

⚙**Code Executor**: Es, actualmente, el encargado de recibir el input del usuario, y coordinar el parseo, traducción y ejecución del mismo

📑**Parser**: Es el encargado de verificar que el código ingresado sea valido, y parsearlo eliminando los comentarios

🗣️**Translator**: Es el encargado de traducir un código parseado a una representación modelada de las instrucción

💻**Q Computer**: Es el modelado de la arquitectura de la maquina Q, que se encarga de ejecutar los programas respetando su ciclo de ejecución