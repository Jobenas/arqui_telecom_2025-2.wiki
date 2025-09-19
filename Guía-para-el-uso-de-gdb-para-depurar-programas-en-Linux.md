
Esta guía sirve como referencia para el uso de la herramienta `gdb` en Linux para poder depurar cualquier programa.

--- 

## 1. Compilar con Información de Depuración

Para que gdb muestre etiquetas y direcciones comprensibles, compila con símbolos:
 
```bash
# C o C++:
gcc -g -O0 programa.c -o programa

# Ensamblador NASM:
nasm -felf64 -g -F dwarf archivo.asm -o archivo.o
ld -o programa archivo.o
```

- `-g`  y `-F dwarf` generan información de depuración.
- `-O0` evita optimizaciones que dificulten el seguimiento paso a paso.  

---
## 2. Iniciar gdb 

```bash
gdb ./programa
```

Comandos iniciales útiles:
  

```gdb
set disassembly-flavor intel   # Usa sintaxis Intel
layout asm                     # Vista de ensamblador en modo TUI
layout regs                    # (opcional) muestra registros en pantalla
```

En modo TUI se puede alternar con **Ctrl+X** luego **A**.

---
## 3. Puntos de Ruptura (Breakpoints)


```gdb
break etiqueta      # interrumpe en una etiqueta de ensamblador
break main          # o en una función C
break *0x400123     # también por dirección de memoria
```

Para listar / eliminar:

```gdb
info break
delete N
```
  
---
## 4. Ejecutar el Programa 

```gdb
run [argumentos]
```

Reinicia con `run` tantas veces como necesites.
 
---
## 5. Avanzar Paso a Paso

| AccIón                                                   | Comando                              | Atajo en TUI |
| -------------------------------------------------------- | ------------------------------------ | ------------ |
| **Ejecutar una línea/instrucción y entrar en llamadas**  | `step` (fuente) / `si` (instrucción) | s            |
| **Ejecutar una línea/instrucción y saltar las llamadas** | `next` / `ni`                        | n            |
| **Continuar hasta el próximo breakpoint**                | `continue`                           | c            |
 
---
## 6. Inspeccionar el Estado

- **Registros:**

  ```gdb
  info registers
  p $rax      # imprime el valor de un registro
  display $rbx # muestra en cada paso
  ```

- **Memoria:**

  ```gdb

  x/10xb direccion   # 10 bytes en hexadecimal

  x/5wd &variable    # 5 enteros de 32 bits en decimal

  ```

  Sufijos útiles:  
  `b` = byte, `h` = 16 bits, `w` = 32 bits, `g` = 64 bits,  
  `x` = hex, `d` = decimal, `c` = carácter.  

- **Código ensamblador actual:**

  ```gdb
  disassemble
  display/i $pc      # muestra la instrucción que se va a ejecutar
  ```

---
## 7. Comandos de Ejecución Útiles

  ```gdb
until etiqueta      # continúa hasta una etiqueta específica
finish              # termina la función actual
quit                # salir de gdb
```

---
## 8. Consejos Prácticos

- Desactivar ASLR para direcciones reproducibles:

  ```gdb
  set disable-randomization on
  ```

- Si el programa se detiene por error (segfault):

  ```gdb
  bt                 # backtrace de la pila
  info registers
  disassemble $rip-16,$rip+16
  ```
 

---

### Resumen Rápido

1. **Compila con `-g`.**
2. **gdb ./programa**
3. **break _start** (o `main`).
4. **run**.
5. **si / ni / s / n** para avanzar.
6. **info registers**, `x/...` para ver datos.
7. **continue / quit** para reanudar o salir.
  
Con esta secuencia se puede inspeccionar memoria, registros y flujo de ejecución de cualquier programa en Linux x86-64.