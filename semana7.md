
# Semana 7: Latches y Señal de Reloj (El Circuito que Recuerda)

**Asignatura:** Diseño de Circuitos · **Unidad 2:** Análisis de la Lógica Secuencial

---

## Introducción y Ejemplo Cotidiano

¿Cómo logra un **pulsador** encender una lámpara con el primer toque y apagarla con el segundo? Cuando soltamos el botón, la entrada siempre regresa al mismo valor lógico (`0`), pero la salida debe ser distinta en cada caso (`1` encendida o `0` apagada). Para conseguirlo, el circuito no puede depender solo del instante actual: necesita **recordar** qué ocurrió antes.

- **Lógica combinacional:** La salida depende únicamente de la entrada presente, expresada como $Y = f(X)$. No guarda información previa.
- **Lógica secuencial:** La salida depende tanto de la entrada presente como del estado almacenado anteriormente: $Y = f(X, \text{estado})$.
- **Realimentación:** Es el mecanismo físico que permite conservar ese estado; consiste en conectar la salida del circuito de vuelta hacia su propia entrada formando un lazo.

---

## 1. El Lazo de Inversores y el Biestable

La unidad elemental de memoria se construye conectando inversores en un lazo cerrado para que se sostengan mutuamente.

- **Biestable (memoria de 1 bit):** Un lazo de **dos inversores** posee exactamente **dos estados estables** ($Q = 1, Q' = 0$ o bien $Q = 0, Q' = 1$). Como el circuito se mantiene indefinidamente en cualquiera de los dos, almacena **1 bit**.
- **Regla de paridad del lazo:**
  - **Número par de inversores:** La señal recorre el lazo y regresa con el mismo valor que tenía al inicio; el circuito es **estable** y funciona como **memoria**.
  - **Número impar de inversores:** La señal regresa invertida y contradice su estado anterior una y otra vez; el circuito nunca se estabiliza y actúa como un **oscilador**.

---

## 2. Compuertas NOR y NAND como Inversores Controlados

Un lazo de inversores simples puede retener un bit, pero no permite modificarlo desde el exterior. Para poder escribir un `0` o un `1` se sustituyen los inversores por compuertas **NOR** o **NAND**, usando una de sus entradas como "interruptor" de control:

| Compuerta | Entrada en reposo (actúa como inversor) | Entrada activa (fuerza una salida fija) |
| :---: | :--- | :--- |
| **NOR** | Con un `0` invierte la otra entrada ($A'$) | Con un `1` fuerza siempre la salida a `0` |
| **NAND** | Con un `1` invierte la otra entrada ($A'$) | Con un `0` fuerza siempre la salida a `1` |

---

## 3. Latch SR (NOR) y Latch S'R' (NAND)

Al cruzar dos compuertas NOR o NAND en realimentación se obtiene un **Latch** (cerrojo), capaz de fijar (`Set`), borrar (`Reset`) o conservar (`Memoria`) un bit.

### Latch SR con compuertas NOR (activo en alto)

Sus entradas responden a pulsos en `1` y su estado de reposo es `00`. Su comportamiento se describe mediante la ecuación característica $Q^+ = S + R' \cdot Q$, siempre bajo la restricción $S \cdot R = 0$.

| $S$ | $R$ | $Q^+$ | $Q'^+$ | Acción |
| :---: | :---: | :---: | :---: | :--- |
| **0** | **0** | $Q$ | $Q'$ | **Memoria** (mantiene el estado anterior) |
| **1** | **0** | `1` | `0` | **Set** (fija la salida en `1`) |
| **0** | **1** | `0` | `1` | **Reset** (reinicia la salida a `0`) |
| **1** | **1** | `0` | `0` | **Prohibido** |

**¿Por qué $S = R = 1$ es un estado prohibido?**

- **Pérdida de complementariedad:** Ambas compuertas reciben un `1` y fuerzan $Q = 0$ y $Q' = 0$ al mismo tiempo. Esto ocurre porque $Q'$ no proviene de un inversor conectado a $Q$, sino de otra compuerta NOR con su propia entrada independiente.
- **Condición de carrera:** Si se sueltan $S$ y $R$ simultáneamente (pasando de `11` a `00`), ambas compuertas compiten por cambiar de estado y el resultado final queda al azar (indefinido). Por regla de diseño se debe asegurar siempre que $S \cdot R = 0$.

### Latch S'R' con compuertas NAND (activo en bajo)

Cumple la misma función que el latch NOR, pero sus entradas son **activas en bajo (`0`)**, por lo que su estado de reposo ocurre cuando $S' = R' = 1$.

| $S'$ | $R'$ | $Q^+$ | $Q'^+$ | Acción |
| :---: | :---: | :---: | :---: | :--- |
| **1** | **1** | $Q$ | $Q'$ | **Memoria** (estado de reposo) |
| **0** | **1** | `1` | `0` | **Set** |
| **1** | **0** | `0` | `1` | **Reset** |
| **0** | **0** | `1` | `1` | **Prohibido** |

### Ejemplo: Diagrama de tiempos del Latch S'R'

Si se aplica una secuencia de 8 intervalos sobre un latch S'R' (activo en bajo), las salidas $Q$ y $Q'$ evolucionan de la siguiente manera:

| Intervalo | $S'$ | $R'$ | $Q$ | $Q'$ | Acción |
| :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | `1` | `1` | `?` | `?` | **Inicio** (en memoria, estado previo desconocido) |
| **2** | `0` | `1` | `1` | `0` | **Set** |
| **3** | `1` | `1` | `1` | `0` | **Memoria** (mantiene el `1`) |
| **4** | `1` | `0` | `0` | `1` | **Reset** |
| **5** | `1` | `1` | `0` | `1` | **Memoria** (mantiene el `0`) |
| **6** | `0` | `1` | `1` | `0` | **Set** |
| **7** | `0` | `0` | `1` | `1` | **Prohibido** ($Q = Q' = 1$) |
| **8** | `1` | `0` | `0` | `1` | **Reset** (definido) |

En este ejemplo destaca el paso del **intervalo 7 al 8**: aunque en el intervalo 7 se entra en el estado prohibido ($Q = Q' = 1$), la salida no queda indefinida en el intervalo 8 porque solo regresa a `1` la entrada $S'$, mientras $R'$ sigue en `0`, imponiendo un *reset* claro ($Q = 0, Q' = 1$). La salida únicamente sería indefinida si ambas entradas se soltaran a la vez (`00` hacia `11`).

---

## 4. Latch D (Eliminación del Estado Prohibido)

El **Latch D** añade una etapa de control con una entrada de dato ($D$) y una línea de habilitación ($EN$) delante de un latch S'R'. Esta estructura impide que las entradas internas se activen al mismo tiempo, eliminando por completo el estado prohibido. Físicamente se implementa con **4 compuertas NAND**, lo que equivale a un único circuito integrado **74LS00**.

| $EN$ | $D$ | $Q^+$ | Acción |
| :---: | :---: | :---: | :--- |
| **0** | $X$ | $Q$ | **Retiene** (ignora a $D$ y mantiene el bit guardado) |
| **1** | **0** | `0` | **Copia $D$** (modo transparente) |
| **1** | **1** | `1` | **Copia $D$** (modo transparente) |

- **Modo transparente ($EN = 1$):** La salida $Q$ refleja directamente cualquier variación en la entrada $D$.
- **Modo retención ($EN = 0$):** El latch se bloquea y conserva el último valor de $D$ registrado antes de que $EN$ bajara a `0`.

---

## 5. Señal de Reloj y Temporización

Para coordinar cuándo deben abrirse o cerrarse los latches se emplea una **señal de reloj**, una onda cuadrada periódica definida por los siguientes parámetros:

- **Período ($T$):** Tiempo total de un ciclo completo, igual a la suma del tiempo en nivel alto ($t_H$) y el tiempo en nivel bajo ($t_L$).
- **Frecuencia ($f$):** Número de ciclos completos por segundo: $f = \frac{1}{T}$.
- **Ciclo de trabajo ($D$):** Porcentaje del período durante el cual la señal permanece en alto: $D = \frac{t_H}{T} \times 100\%$.
- **Flancos:** Transiciones de la señal; el **flanco de subida** marca el paso de `0` a `1` y el **flanco de bajada** el paso de `1` a `0`.

### Tiempos que limitan a un latch

- **Retardo de propagación ($t_{pd}$):** Tiempo que tarda un cambio en la entrada en reflejarse físicamente en la salida $Q$.
- **Tiempo de establecimiento ($t_{su}$):** Intervalo mínimo que el dato $D$ debe permanecer estable *antes* de que $EN$ baje a `0`.
- **Tiempo de retención ($t_h$):** Intervalo mínimo que $D$ debe mantenerse estable *después* de que $EN$ baje a `0`.
- **Metaestabilidad:** Estado inestable e impredecible en la salida que se produce cuando el dato $D$ cambia dentro de la ventana crítica de $t_{su}$ o $t_h$.

### Generación del reloj con NE555 (Modo Astable)

El integrado **NE555** en configuración **astable** genera una señal de reloj continua usando dos resistencias ($R_1, R_2$) y un condensador ($C$):

- **Tiempo en alto:** $t_H = 0{,}693\,(R_1 + R_2)\,C$
- **Tiempo en bajo:** $t_L = 0{,}693 \cdot R_2 \cdot C$
- **Frecuencia de oscilación:** $f = \frac{1{,}44}{(R_1 + 2R_2)\,C}$

Con valores de $R_1 = 10\text{ k}\Omega$, $R_2 = 68\text{ k}\Omega$ y $C = 10\,\mu\text{F}$ se obtiene una frecuencia aproximada de $f \approx 0{,}99\text{ Hz}$ y un ciclo de trabajo $D \approx 53\%$, suficiente para hacer parpadear un LED aproximadamente una vez por segundo.
