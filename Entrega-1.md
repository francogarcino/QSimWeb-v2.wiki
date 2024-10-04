# Casos de uso

![image](https://github.com/user-attachments/assets/b0637910-b886-4481-91a8-64c130f2b02b)

## Tener una sintaxis estricta
- Un usuario escribe un programa en el simulador.
- El editor de código destaca únicamente código que respete la sintaxis del lenguaje Q:
  - Instrucciones, modos y hexadecimales en mayúscula.
  - Prefijo de inmediatos y directos (`0x`) con la 'x' minúscula.
- Si el código cumple la sintaxis, lo ejecutara

## Ver todos los errores
- Un usuario escribe un programa en el simulador.
- Mientras el usuario va escribiendo se resaltan errores de sintaxis, instrucciones incompletas o código invalido
- Si el programa tiene varios errores, se marcan todos los errores en simultaneo, incluyendo:
  - Una marca en la instrucción
  - Una descripción a la derecha del editor, con la descripción del error

## Tener una descripción mejorada de los errores
- Un usuario escribe un programa en el simulador.
- Si el simulador detecta errores, muestra una descripción mejorada del error, indicando la instrucción y el offset del error

## Ver representaciones de los registros
- Un usuario escribe un programa en el simulador y lo ejecuta
- El simulador muestra la representación de los registros especiales en:
  - Hexadecimal
  - Binario
  - **No** en decimal, como estaba