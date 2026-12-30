# Semana 8: Flip-Flops Disparados por Flanco (El Circuito que Espera su Momento)

**Asignatura:** Diseño de Circuitos · **Unidad 2:** Análisis de la Lógica Secuencial

---

## Introducción y Ejemplo Cotidiano

¿Qué diferencia hay entre mirar por una **ventana** y tomar una **fotografía**? Por la ventana vemos todo lo que cambia mientras está abierta; la foto, en cambio, guarda solo lo que había en el instante del disparo.

- **Latch D (Semana 7):** Es la ventana. Mientras $EN = 1$ está en modo transparente y cualquier cambio en $D$ pasa a la salida.
- **Flip-flop:** Es la fotografía. Solo toma el dato en el **flanco** del reloj y lo conserva hasta el siguiente flanco activo.

Esta semana también se responde por completo la pregunta de la Semana 7: el circuito que enciende una lámpara con el primer toque y la apaga con el segundo es un **flip-flop T**.

> **Conocimientos previos (Semana 7):** latch SR y latch D, estado prohibido, señal de reloj, flancos y tiempos $t_{su}$ y $t_h$. En las tablas, $Q$ es el estado **antes** del flanco y $Q^+$ el estado **después** del flanco.

---

## 1. Del Latch al Flip-Flop

El problema del latch es que su salida puede cambiar varias veces mientras está habilitado. Si esa salida realimenta su propia entrada, el valor final no se puede controlar. La solución es reducir el momento de lectura a un solo instante.

### Estructura maestro-esclavo

Una forma de lograrlo es conectar **dos latches D en serie** con habilitaciones opuestas:

```text
          ┌──────────┐        ┌──────────┐
 D ───────┤ Latch D  ├────────┤ Latch D  ├───── Q
          │ maestro  │        │ esclavo  │
          └────┬─────┘        └────┬─────┘
            EN = CLK'           EN = CLK
```

- **Con $CLK = 0$:** El maestro está abierto y sigue a $D$; el esclavo está cerrado y mantiene $Q$.
- **Cuando $CLK$ sube a `1`:** El maestro se cierra con el último valor de $D$ y el esclavo se abre, por lo que ese valor aparece en $Q$.

Como los dos latches nunca están abiertos a la vez, la salida solo cambia en el **flanco de subida**.

### Tipos de flanco y su símbolo

| Flanco activo | Transición | Símbolo en la entrada $CLK$ |
| :---: | :---: | :--- |
| **Subida (↑)** | `0` a `1` | Triángulo (`>`) |
| **Bajada (↓)** | `1` a `0` | Burbuja y triángulo (`o>`) |

### ¿Qué pasa con los tiempos?

Los tiempos vistos en el latch siguen existiendo, pero ahora se miden respecto al **flanco activo**:

- **Establecimiento ($t_{su}$):** La entrada debe estar estable *antes* del flanco.
- **Retención ($t_h$):** La entrada debe seguir estable *después* del flanco.

Si la entrada cambia dentro de esa ventana, el flip-flop puede entrar en **metaestabilidad**.

---

## 2. Flip-Flop D (Copia el Dato)

En cada flanco activo, $Q$ toma el valor de $D$. Es el más sencillo y se usa para armar **registros**, porque cada uno guarda un bit.

| $CLK$ | $D$ | $Q^+$ | Acción |
| :---: | :---: | :---: | :--- |
| ↑ | **0** | `0` | **Guarda un `0`** |
| ↑ | **1** | `1` | **Guarda un `1`** |
| Sin flanco | $X$ | $Q$ | **Memoria** |

$$Q^+ = D$$

**Circuito integrado 74LS74:** contiene dos flip-flops D independientes, activos en flanco de **subida**.

---

## 3. Flip-Flop JK (Aprovecha el Estado Prohibido)

Funciona como un latch SR, donde $J$ equivale a *Set* y $K$ equivale a *Reset*. La mejora está en la combinación `11`: en lugar de ser prohibida, **invierte** la salida.

| $CLK$ | $J$ | $K$ | $Q^+$ | Acción |
| :---: | :---: | :---: | :---: | :--- |
| ↓ | **0** | **0** | $Q$ | **Memoria** |
| ↓ | **0** | **1** | `0` | **Reset** |
| ↓ | **1** | **0** | `1` | **Set** |
| ↓ | **1** | **1** | $Q'$ | **Conmutación** (*toggle*) |

$$Q^+ = J\,Q' + K'\,Q$$

La ecuación se lee por partes: si $Q = 0$, solo importa $J$ (decide si sube a `1`); si $Q = 1$, solo importa $K$ (decide si baja a `0`).

**Circuito integrado 74LS76A:** contiene dos flip-flops JK, activos en flanco de **bajada**.

---

## 4. Flip-Flop T (El de la Lámpara)

Se obtiene al unir las entradas $J$ y $K$ de un flip-flop JK en una sola entrada $T$. Solo tiene dos opciones: mantener o invertir.

| $CLK$ | $T$ | $Q^+$ | Acción |
| :---: | :---: | :---: | :--- |
| ↓ | **0** | $Q$ | **Memoria** |
| ↓ | **1** | $Q'$ | **Conmutación** |
| Sin flanco | $X$ | $Q$ | **Memoria** |

$$Q^+ = T\,Q' + T'\,Q = T \oplus Q$$

- **Lámpara con pulsador:** Con $T = 1$ fijo y el pulsador conectado a $CLK$, cada toque produce un flanco activo e invierte $Q$: el primero enciende y el segundo apaga. En el montaje real el pulsador necesita un circuito **antirrebote**, porque el contacto vibra y un solo toque puede contarse como varios.
- **Divisor de frecuencia:** Con $T = 1$ y un reloj continuo, $Q$ necesita dos flancos activos para completar un ciclo, así que su frecuencia es la mitad:

$$f_Q = \frac{f_{CLK}}{2} \qquad\qquad f_n = \frac{f_{CLK}}{2^n} \;\text{ (con } n \text{ etapas en cascada)}$$

**Ejemplo:** con el NE555 de la Semana 7 ($f \approx 0{,}99\text{ Hz}$), un LED conectado a $Q$ parpadea a unos $0{,}5\text{ Hz}$, es decir, un ciclo cada 2 segundos aproximadamente. Además, el ciclo de trabajo pasa a ser del **50 %**, porque $Q$ dura un período completo del reloj en cada nivel.

---

## 5. Entradas Asíncronas (Preset y Clear)

Las entradas $D$, $J$, $K$ y $T$ son **síncronas**: esperan al reloj. En cambio, *Preset* y *Clear* actúan **de inmediato** y tienen **prioridad** sobre las demás. Sirven para llevar el circuito a un estado inicial conocido al encenderlo.

En el 74LS74 y el 74LS76A son **activas en bajo**:

| $\overline{PRE}$ | $\overline{CLR}$ | $Q$ | $Q'$ | Acción |
| :---: | :---: | :---: | :---: | :--- |
| **1** | **1** | Según reloj | Según reloj | **Operación normal** |
| **0** | **1** | `1` | `0` | **Preset** |
| **1** | **0** | `0` | `1` | **Clear** |
| **0** | **0** | `1` | `1` | **No permitido** |

La última fila es el mismo problema del latch S'R': las dos salidas quedan en `1` y, si ambas entradas se sueltan a la vez, el resultado es impredecible.

> **En el montaje:** si no se usan, $\overline{PRE}$ y $\overline{CLR}$ se conectan a $V_{CC}$. Dejarlas al aire puede provocar cambios por ruido.

---

## 6. Tabla Característica y Tabla de Excitación

Las dos tablas tienen la misma información, pero responden preguntas opuestas:

- **Tabla característica (para analizar):** Conozco las entradas y $Q$, ¿cuál será $Q^+$? Son las tablas de las secciones 2, 3 y 4.
- **Tabla de excitación (para diseñar):** Conozco $Q$ y el $Q^+$ que quiero, ¿qué debo poner en las entradas?

| $Q$ | $Q^+$ | $D$ | $J$ | $K$ | $T$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **0** | **0** | `0` | `0` | `X` | `0` |
| **0** | **1** | `1` | `1` | `X` | `1` |
| **1** | **0** | `0` | `X` | `1` | `1` |
| **1** | **1** | `1` | `X` | `0` | `0` |

**¿De dónde salen las `X` del JK?** Para pasar de `0` a `1` hay dos caminos: *set* ($J = 1, K = 0$) o conmutar ($J = 1, K = 1$). En ambos $J = 1$ y $K$ da igual, por eso $K = X$. Estas `X` son las condiciones *don't care* de la Semana 3 y permiten formar grupos más grandes en el K-Map.

---

## 7. Conversión entre Flip-Flops

Si no se dispone del flip-flop necesario, se puede construir con otro y algunas compuertas. Se igualan las ecuaciones características de ambos.

**Ejemplo: obtener un T a partir de un D.** El D cumple $Q^+ = D$ y se busca $Q^+ = T \oplus Q$, entonces basta con hacer $D = T \oplus Q$ (una XOR del 74LS86).

| Se necesita | Se tiene | Conexión |
| :---: | :---: | :--- |
| **D** | JK | $J = D$, $K = D'$ |
| **T** | JK | $J = K = T$ |
| **T** | D | $D = T \oplus Q$ |
| **JK** | D | $D = J\,Q' + K'\,Q$ |

Caso particular: si $T = 1$, la conexión se reduce a $D = Q'$. Así, un solo 74LS74 **sin compuertas adicionales** funciona como divisor de frecuencia.

---

## 8. Ejemplo: Evolución de un Flip-Flop JK

Un JK activo en flanco de bajada empieza en $Q = 0$. Se aplican seis flancos y, en el último, $\overline{CLR}$ permanece en `0`:

| Flanco | $\overline{CLR}$ | $J$ | $K$ | $Q$ | $Q^+$ | Acción |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **1** | `1` | `1` | `1` | `0` | `1` | **Conmutación** |
| **2** | `1` | `1` | `0` | `1` | `1` | **Set** (ya estaba en `1`) |
| **3** | `1` | `0` | `1` | `1` | `0` | **Reset** |
| **4** | `1` | `0` | `0` | `0` | `0` | **Memoria** |
| **5** | `1` | `1` | `1` | `0` | `1` | **Conmutación** |
| **6** | `0` | `1` | `0` | `0` | `0` | **Clear** (ignora $J$ y $K$) |

En el **flanco 6** se ve la prioridad de la entrada asíncrona. $J = 1$ y $K = 0$ piden un *set*, pero gana $\overline{CLR}$. De hecho, $Q$ ya había bajado a `0` en el momento en que se activó $\overline{CLR}$, sin esperar al reloj; por eso la columna $Q$ de esa fila vale `0` y no `1`.

---

## Resumen de la semana

1. El **latch** responde al nivel de su habilitación; el **flip-flop** solo al **flanco** activo del reloj.
2. **D:** $Q^+ = D$. Copia el dato y se usa en registros.
3. **JK:** $Q^+ = J\,Q' + K'\,Q$. Convierte el estado prohibido del SR en conmutación.
4. **T:** $Q^+ = T \oplus Q$. Mantiene o invierte; se usa en contadores y divisores de frecuencia.
5. $\overline{PRE}$ y $\overline{CLR}$ no esperan al reloj y tienen prioridad sobre las entradas síncronas.
6. La **tabla característica** sirve para analizar y la **tabla de excitación** para diseñar (Semana 9).

---

## Autoevaluación

1. En un latch D y en un flip-flop D de flanco de subida, $D$ cambia de `0` a `1` mientras $EN$ y $CLK$ se mantienen en `1`. Si ambos tenían $Q = 0$, ¿qué ocurre con cada salida?
2. Un reloj de $8\text{ Hz}$ pasa por tres flip-flops T en cascada con $T = 1$. ¿Qué frecuencia hay en la última salida?
3. ¿Qué valores de $J$ y $K$ llevan un flip-flop de $Q = 1$ a $Q^+ = 0$?
4. Un 74LS74 tiene $D = 1$, $\overline{PRE} = 1$ y $\overline{CLR} = 0$. Llega un flanco de subida, ¿cuánto vale $Q$?

<details>
<summary>Ver respuestas</summary>

1. El latch está transparente, así que su salida pasa a `1`. El flip-flop no recibe ningún flanco y mantiene $Q = 0$.
2. $f = \frac{8}{2^3} = 1\text{ Hz}$.
3. $J = X$ y $K = 1$: sirve tanto el *reset* (`01`) como la conmutación (`11`).
4. $Q = 0$, porque $\overline{CLR}$ tiene prioridad sobre $D$ y sobre el reloj.

</details>
