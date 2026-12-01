# Semana 5: Encaminamiento y Visualización de Datos con Bloques Combinacionales

**Asignatura:** Diseño de Circuitos · **Unidad 1:** Análisis de Lógica Combinacional con Diseño Clásico

---

## Introducción y Ejemplos Cotidianos

¿Cómo sabe un sistema digital qué acción ejecutar cuando interactuamos con él (por ejemplo, al presionar la tecla **"A"** en un teclado o el botón de un piso en un **ascensor**)? Para lograrlo, los circuitos combinacionales cumplen dos tareas principales:

- **Convertir representaciones:**
  - **Codificador:** Convierte de línea a número (ej. detecta qué tecla física presionaste y la traduce a un código binario).
  - **Decodificador:** Convierte de número a línea (es la operación inversa al codificador).
- **Encaminar datos:**
  - **Multiplexor (MUX):** Conmutador de varias entradas a una sola salida.
  - **Demultiplexor (DEMUX):** Conmutador de una sola entrada hacia varias salidas posibles.

---

## 1. Multiplexores (MUX)

Un **MUX** tiene varias entradas de datos, líneas de selección ($S_1, S_0$) y **una única salida**. Los selectores deciden cuál de las entradas pasa hacia la salida.

### Implementación de funciones con MUX 4:1

Cuando tenemos una función de **3 variables** ($A, B, C$), podemos implementarla usando un MUX 4:1 (que tiene 4 entradas y 1 salida) agrupando las variables así:

- Las variables $A$ y $B$ se conectan a las líneas de selección ($S_1, S_0$).
- La variable $C$ actúa como **dato** en las entradas del MUX.

| Selección ($AB$) | Comportamiento de la salida respecto a $C$ |
| :---: | :--- |
| **00** | Depende directamente de $C$ ($I_0 = C$) |
| **01** | Es igual a $C$ pero invertido ($I_1 = C'$) |
| **10** | Siempre será `0` ($I_2 = 0$) |
| **11** | Siempre será `1` ($I_3 = 1$) |

---

## 2. Decodificadores y Demultiplexores (DEMUX)

Un **decodificador con habilitación (Enable)** realiza exactamente el mismo trabajo que un **DEMUX**.

### Circuito Integrado 74LS138 (Decodificador / DEMUX)

Este integrado funciona como decodificador (y al usar su habilitación, como DEMUX) bajo las siguientes condiciones:

- **Condición de trabajo:** Solo trabaja si $G_1 = 1$, $\overline{G_A} = 0$ y $\overline{G_B} = 0$.
- **Estado habilitado vs. deshabilitado:** La señal $G_1$ habilita el chip para que opere como decodificador. Si el integrado está **deshabilitado**, todas sus salidas (como $\overline{Y_2}$) permanecerán siempre en `1`.

---

## 3. Codificadores con Prioridad

Un codificador convierte una línea activa en un código binario, realizando la función inversa a un decodificador.

### Circuito Integrado 74LS148

Es un codificador con prioridad. Si se presionan **dos teclas al mismo tiempo**, el circuito imprime únicamente el código de la tecla con mayor prioridad e ignora ("borra") la otra.

---

## 4. Visualización: Display de 7 Segmentos

Un **display** está compuesto por LEDs internos dispuestos en forma de un número **8**. Cada barra o línea negra es un LED independiente identificado con una letra. Al conectarlo a un decodificador, cada salida controla un LED específico para formar el número deseado.

```text
   ─ a ─
  f     b
   ─ g ─
  e     c
   ─ d ─
