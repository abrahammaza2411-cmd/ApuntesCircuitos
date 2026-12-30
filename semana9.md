# Semana 9: Circuitos Secuenciales Síncronos y Máquinas de Estados Finitos (El Circuito que Sigue un Plan)

**Asignatura:** Diseño de Circuitos · **Unidad 2:** Análisis de la Lógica Secuencial
---

## Introducción y Ejemplo Cotidiano

¿Cómo sabe una **cerradura electrónica** que la clave es correcta si las teclas se presionan una por una? Cada tecla por separado no dice nada: el circuito debe recordar **en qué parte de la clave va**. Si la tecla es la esperada, avanza; si no lo es, retrocede. Al completar la clave, abre.

- **Estado:** Es ese "en qué parte voy", el resumen de lo que ha ocurrido hasta el momento. Se guarda en flip-flops.
- **Circuito secuencial síncrono:** Circuito con memoria en el que **todos los flip-flops comparten el mismo reloj**, de modo que el estado solo cambia en el flanco activo.
- **Máquina de estados finitos (FSM):** Modelo que describe el circuito como un conjunto limitado de estados y las condiciones para pasar de uno a otro.

> **Conocimientos previos:** K-Maps y condiciones *don't care* (Semana 3), procedimiento de diseño (Semana 4) y ecuaciones características y tabla de excitación de los flip-flops (Semana 8).

---

## 1. Estructura de una Máquina de Estados

Toda FSM une lo visto en las unidades anteriores: lógica **combinacional** para decidir y **flip-flops** para recordar.

```mermaid
flowchart LR
    X["Entrada x"] --> LS["Lógica de<br/>estado siguiente"]
    LS --> FF["Flip-flops<br/>(memoria)"]
    CLK["Reloj"] --> FF
    FF --> LO["Lógica<br/>de salida"]
    LO --> Z["Salida z"]
    FF -->|"estado actual"| LS
    X -.->|"solo Mealy"| LO
```

| Bloque | Tipo | Función |
| :---: | :---: | :--- |
| **Lógica de estado siguiente** | Combinacional | Decide a qué estado ir según la entrada y el estado actual |
| **Memoria** | Secuencial | Guarda el estado y lo actualiza en cada flanco |
| **Lógica de salida** | Combinacional | Genera la salida |

**¿Cuántos flip-flops se necesitan?** Con $n$ flip-flops se representan hasta $2^n$ estados. Por ejemplo, 3 estados necesitan 2 flip-flops y sobra un código; 5 estados necesitan 3 flip-flops y sobran tres.

---

## 2. Máquinas de Moore y de Mealy

La diferencia está en **de qué depende la salida**:

- **Moore:** $z = f(\text{estado})$. La salida se escribe dentro del estado.
- **Mealy:** $z = f(\text{estado}, x)$. La salida se escribe sobre la flecha, como `entrada/salida`.

| Aspecto | Moore | Mealy |
| :---: | :--- | :--- |
| **Cambio de la salida** | Solo después de un flanco | En cuanto cambia la entrada o el estado |
| **Cantidad de estados** | Igual o mayor | Igual o menor |
| **Ventaja** | Salida estable durante todo el ciclo | Responde sin esperar al siguiente flanco |
| **Desventaja** | Reacciona más tarde | Un ruido en la entrada puede llegar a la salida |

---

## 3. Análisis: del Circuito al Comportamiento

Analizar es recibir un circuito ya armado y averiguar **qué hace**:

1. Escribir las ecuaciones de entrada de cada flip-flop y la de la salida.
2. Reemplazarlas en la ecuación característica para obtener $Q^+$.
3. Llenar la tabla de estados.
4. Dibujar el diagrama e interpretarlo.

### Ejemplo: circuito con dos flip-flops T

Se tiene un circuito con dos flip-flops T ($A$ y $B$), una entrada $x$ y una salida $z$:

$$T_A = B\,x \qquad\qquad T_B = x \qquad\qquad z = A\,B$$

*Paso 2.* Como en el flip-flop T se cumple $Q^+ = T \oplus Q$:

$$A^+ = A \oplus (B\,x) \qquad\qquad B^+ = B \oplus x$$

*Paso 3, tabla de estados:*

| Estado | $A\,B$ | $A^+B^+$ con $x = 0$ | $A^+B^+$ con $x = 1$ | $z$ |
| :---: | :---: | :---: | :---: | :---: |
| **E0** | `00` | `00` | `01` | `0` |
| **E1** | `01` | `01` | `10` | `0` |
| **E2** | `10` | `10` | `11` | `0` |
| **E3** | `11` | `11` | `00` | `1` |

*Paso 4, diagrama:*

```mermaid
stateDiagram-v2
    direction LR
    state "E0 / z=0" as E0
    state "E1 / z=0" as E1
    state "E2 / z=0" as E2
    state "E3 / z=1" as E3
    E0 --> E0 : 0
    E0 --> E1 : 1
    E1 --> E1 : 0
    E1 --> E2 : 1
    E2 --> E2 : 0
    E2 --> E3 : 1
    E3 --> E3 : 0
    E3 --> E0 : 1
```

**Interpretación:** es un **contador de 2 bits con habilitación**. Con $x = 1$ cuenta $0, 1, 2, 3$ y vuelve a empezar; con $x = 0$ se detiene y conserva la cuenta. La salida avisa cuando llega a 3 y, como solo depende de $A$ y $B$, es una máquina de **Moore**.

---

## 4. Diseño: del Problema al Circuito

Es el camino inverso y amplía el procedimiento combinacional de la Semana 4:

| Paso | Qué se hace |
| :---: | :--- |
| **1. Especificación** | Definir entradas, salidas y el comportamiento esperado, sin ambigüedades |
| **2. Diagrama de estados** | Elegir Moore o Mealy y decidir qué recuerda cada estado |
| **3. Tabla de estados** | Pasar el diagrama a tabla y unir los estados equivalentes |
| **4. Asignación** | Dar un código binario a cada estado |
| **5. Excitación** | Elegir el flip-flop y obtener sus entradas con la tabla de excitación |
| **6. Simplificación** | Minimizar cada entrada y cada salida con un K-Map |
| **7. Esquema y prueba** | Dibujar, simular y revisar los estados no usados |

**Estados equivalentes:** dos estados se pueden unir si, para cada entrada, producen la **misma salida** y van al **mismo estado siguiente** (o a estados que también son equivalentes).

---

## 5. Ejemplo de Diseño: Detector de la Secuencia `110`

Se necesita un circuito que reciba un bit $x$ por ciclo y active $z = 1$ cuando los tres últimos bits sean `1`, `1`, `0`, en ese orden. Es una versión reducida de la cerradura de la introducción.

### 5.1 Versión Mealy

*Paso 2.* Cada estado recuerda cuánto de la secuencia se ha completado:

- **S0:** Nada útil todavía.
- **S1:** Llegó `1`.
- **S2:** Llegó `11`.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> S0
    S0 --> S0 : 0/0
    S0 --> S1 : 1/0
    S1 --> S0 : 0/0
    S1 --> S2 : 1/0
    S2 --> S0 : 0/1
    S2 --> S2 : 1/0
```

**¿Por qué S2 se queda en S2 al recibir otro `1`?** Porque en `111` los dos últimos bits siguen siendo `11`. No se pierde el avance: basta con que llegue un `0` para completar la secuencia.

*Pasos 3 y 4.* Se asigna S0 = `00`, S1 = `01` y S2 = `10`. El código `11` no se usa y se trata como *don't care*.

| Fila | Estado | $A$ | $B$ | $x$ | $A^+$ | $B^+$ | $z$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | **S0** | 0 | 0 | 0 | `0` | `0` | `0` |
| 1 | **S0** | 0 | 0 | 1 | `0` | `1` | `0` |
| 2 | **S1** | 0 | 1 | 0 | `0` | `0` | `0` |
| 3 | **S1** | 0 | 1 | 1 | `1` | `0` | `0` |
| 4 | **S2** | 1 | 0 | 0 | `0` | `0` | `1` |
| 5 | **S2** | 1 | 0 | 1 | `1` | `0` | `0` |
| 6 | No usado | 1 | 1 | 0 | `X` | `X` | `X` |
| 7 | No usado | 1 | 1 | 1 | `X` | `X` | `X` |

*Pasos 5 y 6.* Con flip-flops D se cumple $D = Q^+$, así que las columnas $A^+$ y $B^+$ pasan directamente al K-Map:

```text
 D_A                              D_B                              z
       B x                              B x                              B x
 A    00  01  11  10              A    00  01  11  10              A    00  01  11  10
 0  |  0 | 0 | 1 | 0 |            0  |  0 | 1 | 0 | 0 |            0  |  0 | 0 | 0 | 0 |
 1  |  0 | 1 | X | X |            1  |  0 | 0 | X | X |            1  |  1 | 0 | X | X |
```

- **$D_A$:** dos grupos de 2, $\{m_3, m_7\} = B\,x$ y $\{m_5, m_7\} = A\,x$, que aprovechan la `X` de $m_7$.
- **$D_B$:** el `1` de $m_1$ no tiene vecinos con los que agruparse.
- **$z$:** un grupo de 2, $\{m_4, m_6\} = A\,x'$.

$$D_A = A\,x + B\,x = x\,(A + B) \qquad\qquad D_B = A'B'x \qquad\qquad z = A\,x'$$

*Paso 7, estado no usado.* Si el circuito arranca en `11`, con $x = 0$ pasa a `00` y con $x = 1$ pasa a `10`: siempre **regresa a un estado válido** en un flanco. Aun así, con $x = 0$ daría un $z = 1$ falso, por lo que conviene iniciar en `00` usando $\overline{CLR}$.

**Chips necesarios:** un 74LS74 (dos flip-flops D, que ya entregan $A'$ y $B'$), un 74LS08, un 74LS32 y un 74LS04.

### 5.2 El mismo diseño con flip-flops JK

Solo cambia el paso 5. Se usa la tabla de excitación del JK sobre las mismas transiciones:

| Fila | $A\,B\,x$ | $A^+B^+$ | $J_A$ | $K_A$ | $J_B$ | $K_B$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | `000` | `00` | `0` | `X` | `0` | `X` |
| 1 | `001` | `01` | `0` | `X` | `1` | `X` |
| 2 | `010` | `00` | `0` | `X` | `X` | `1` |
| 3 | `011` | `10` | `1` | `X` | `X` | `1` |
| 4 | `100` | `00` | `X` | `1` | `0` | `X` |
| 5 | `101` | `10` | `X` | `0` | `0` | `X` |

$$J_A = B\,x \qquad K_A = x' \qquad\qquad J_B = A'x \qquad K_B = 1 \qquad\qquad z = A\,x'$$

La lógica de estado siguiente se reduce a dos AND y un inversor, frente a la OR y las tres AND de la versión con D. A cambio, hay que obtener **el doble de ecuaciones** de entrada.

### 5.3 Versión Moore

En Moore la salida pertenece al estado, así que se agrega uno que signifique "secuencia detectada":

- **S3:** Llegó `110`, con $z = 1$.

```mermaid
stateDiagram-v2
    direction LR
    state "S0 / z=0" as S0
    state "S1 / z=0" as S1
    state "S2 / z=0" as S2
    state "S3 / z=1" as S3
    [*] --> S0
    S0 --> S0 : 0
    S0 --> S1 : 1
    S1 --> S0 : 0
    S1 --> S2 : 1
    S2 --> S3 : 0
    S2 --> S2 : 1
    S3 --> S0 : 0
    S3 --> S1 : 1
```

Desde S3, un `1` lleva a S1 porque puede ser el inicio de otra secuencia.

| Estado | $A\,B$ | $A^+B^+$ con $x = 0$ | $A^+B^+$ con $x = 1$ | $z$ |
| :---: | :---: | :---: | :---: | :---: |
| **S0** | `00` | `00` | `01` | `0` |
| **S1** | `01` | `00` | `10` | `0` |
| **S2** | `10` | `11` | `10` | `0` |
| **S3** | `11` | `00` | `01` | `1` |

$$D_A = A\,B' + A'B\,x \qquad\qquad D_B = A'B'x + A\,B\,x + A\,B'x' \qquad\qquad z = A\,B$$

Aquí se usan los cuatro códigos, por lo que no hay `X` que ayuden y las ecuaciones quedan más largas.

### 5.4 Comprobación

Se aplica la entrada `11011100` empezando en S0:

| Ciclo | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $x$ | `1` | `1` | `0` | `1` | `1` | `1` | `0` | `0` |
| Estado actual (Mealy) | S0 | S1 | S2 | S0 | S1 | S2 | S2 | S0 |
| $z$ Mealy (antes del flanco) | `0` | `0` | **`1`** | `0` | `0` | `0` | **`1`** | `0` |
| Estado siguiente (Moore) | S1 | S2 | S3 | S1 | S2 | S2 | S3 | S0 |
| $z$ Moore (después del flanco) | `0` | `0` | **`1`** | `0` | `0` | `0` | **`1`** | `0` |

Las dos versiones encuentran las mismas dos secuencias. La diferencia está en el momento: Mealy activa $z$ en cuanto llega el `0`, mientras que Moore espera al flanco y luego mantiene la salida durante todo el ciclo siguiente.

---

## Resumen de la semana

1. Una **FSM** combina lógica de estado siguiente, flip-flops con un reloj común y lógica de salida. Con $n$ flip-flops hay hasta $2^n$ estados.
2. **Moore:** la salida depende solo del estado. **Mealy:** depende del estado y de la entrada.
3. **Análisis:** circuito → ecuaciones → tabla de estados → diagrama.
4. **Diseño:** problema → diagrama → tabla → asignación → excitación → K-Map → circuito.
5. Con flip-flops **D** el diseño es directo ($D = Q^+$); con **JK** hay más ecuaciones, pero sus `X` suelen simplificarlas.
6. Los **estados no usados** sirven como *don't care*, pero se debe comprobar que el circuito pueda salir de ellos.

---

## Autoevaluación

1. ¿Cuántos flip-flops necesita una máquina de 6 estados y cuántos códigos sobran?
2. En el contador de la sección 3, el estado es `10` y se aplican tres flancos con $x = 1, 0, 1$. ¿En qué estado termina?
3. La salida de un circuito es $z = A + B\,x$. ¿Es Moore o Mealy?
4. En el detector `110`, ¿cuántas veces se activa $z$ con la entrada `1111010110`?

<details>
<summary>Ver respuestas</summary>

1. Se necesitan 3 flip-flops ($2^3 = 8$) y sobran 2 códigos.
2. `10` → `11` (con $x = 1$) → `11` (con $x = 0$) → `00` (con $x = 1$). Termina en `00`.
3. Mealy, porque la salida depende también de la entrada $x$.
4. Dos veces: en el quinto bit (los dos `1` anteriores y ese `0`) y en el décimo.

</details>
