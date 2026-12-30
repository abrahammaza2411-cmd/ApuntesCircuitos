<div align="center">

# 📙 Unidad 2
## Análisis de la Lógica Secuencial con Diseño Clásico
*Semanas 5 a 9*

[⬅️ Anterior: Unidad 1](unidad1.md) · [🏠 Inicio](README.md) · [Siguiente: Unidad 3 ➡️](unidad3.md)

</div>

---

## 📖 Descripción de la unidad

Esta unidad abarca el encaminamiento y visualización de datos con bloques combinacionales estándar e introduce la **lógica secuencial con diseño clásico** mediante realimentación, *latches*, señales de reloj, *flip-flops* y **máquinas de estados finitos**. En esta etapa se trabaja con simulaciones en **Multisim** y montaje con **componentes físicos reales**.

---

## 🗺️ Ruta de aprendizaje

```mermaid
flowchart LR
    S5["<b>Semana 5</b><br/>Encaminamiento<br/>y visualización"] --> S6["<b>Semana 6</b><br/>(Pendiente)"]
    S6 --> S7["<b>Semana 7</b><br/>Latches y señal<br/>de reloj (555)"]
    S7 --> S8["<b>Semana 8</b><br/>Flip-flops<br/>D, JK y T"]
    S8 --> S9["<b>Semana 9</b><br/>Máquinas de<br/>estados finitos"]

    style S6 stroke-dasharray: 5 5
```

---

## 📑 Contenidos por semana

| Semana | Tema | Qué se aprende | Estado | Apunte |
|:---:|---|---|:---:|:---:|
| **5** | Encaminamiento y visualización de datos | Multiplexores y demultiplexores · Decodificadores y codificadores · *Chip Select* · BCD a 7 segmentos · Integración de bloques | ✅ Completa | [📄 Abrir](semana5.md) |
| **6** | *Por completar* | *Semana pendiente por realizar* | ⏳ Pendiente | *No disponible* |
| **7** | Análisis de la lógica secuencial | Realimentación y memoria de un bit · *Latch* SR (NAND y NOR) y *latch* D · Estado prohibido · Señal de reloj, ciclo de trabajo y diagramas de tiempo · Tiempos de establecimiento, mantenimiento y propagación · Temporizador 555 en configuración astable · Práctica APE 06 | ✅ Completa | [📄 Abrir](semana7.md) |
| **8** | Flip-flops disparados por flanco | Del *latch* al *flip-flop* (maestro-esclavo) · *Flip-flops* D, JK y T · Divisor de frecuencia · Entradas asíncronas *Preset* y *Clear* · Tablas característica y de excitación · Conversión entre *flip-flops* | ✅ Completa | [📄 Abrir](semana8.md) |
| **9** | Circuitos secuenciales síncronos y máquinas de estados finitos | Estructura de una FSM · Modelos de Moore y Mealy · Análisis de circuitos secuenciales · Procedimiento de diseño · Detector de la secuencia `110` con *flip-flops* D y JK · Estados no usados | ✅ Completa | [📄 Abrir](semana9.md) |

---

## 🎯 Al terminar la unidad se podrá

- 🔀 Usar multiplexores, decodificadores y codificadores, y manejar displays de 7 segmentos.
- 💾 Explicar la diferencia entre lógica combinacional y secuencial, y almacenar un bit mediante *latches* SR y D identificando el estado prohibido.
- ⏱️ Trazar diagramas de tiempo, interpretar tiempos de establecimiento, mantenimiento y propagación, y generar una señal de reloj con el temporizador **555**.
- 🔁 Usar *flip-flops* D, JK y T, sus entradas asíncronas y sus tablas característica y de excitación.
- 🧭 Analizar y diseñar máquinas de estados finitos con los modelos de Moore y Mealy, desde el diagrama de estados hasta el circuito.
- 🔧 Simular circuitos digitales en **Multisim** y trasladar los diseños al montaje sobre protoboard con circuitos integrados reales.
- 📌 *(Se completarán los objetivos restantes cuando se realice la semana 6).*

---

## 🛠️ Herramientas y componentes de la unidad

| Herramienta / Componente | Uso |
|---|---|
| **Multisim** | Simulación de circuitos digitales, análisis de señales y verificación previa al montaje |
| **Protoboard y componentes reales** | Armado físico, cableado, pruebas con pulsadores, LEDs y verificación en hardware real |
| **Temporizador NE555** | Generación de señal de reloj en configuración astable |
| **74LS00 · 02** | Compuertas NAND y NOR físicas para la construcción de *latches* SR y D |
| **74LS74 · 76A** | *Flip-flops* D (flanco de subida) y JK (flanco de bajada) |
| **74LS04 · 08 · 32 · 86** | Compuertas NOT, AND, OR y XOR para la lógica de estado siguiente, la de salida y las conversiones |
| **74LS138 · 139 · 148** | Decodificadores y codificador con prioridad |
| **74LS151 · 153 · 157** | Multiplexores |
| **74LS47 · 48** | Decodificadores BCD a 7 segmentos |

---

<div align="center">

[⬅️ Anterior: Unidad 1](unidad1.md) · [🏠 Inicio](README.md) · [Siguiente: Unidad 3 ➡️](unidad3.md)

</div>
