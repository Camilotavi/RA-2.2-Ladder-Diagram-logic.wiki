## 2. Tarea 1: Simulación en CODESYS con HMI

### 2.1 Descripción General de la Simulación

Para la primera parte del proyecto se utilizó **CODESYS** como entorno de desarrollo y simulación. En lugar de conectar sensores físicos reales, el nivel del tanque se representa mediante una variable entera (`iLevel`) con un rango de **0 a 100**, donde 0 corresponde a un tanque completamente vacío y 100 a un tanque completamente lleno.

El operario puede interactuar con la simulación a través de dos switches en la HMI en la parte izquierda:
- **Subir:** activa el llenado progresivo del tanque.
- **Bajar:** activa el vaciado progresivo del tanque.

El nivel actual se visualiza en una **barra de progreso**, y cinco indicadores tipo LED muestran el estado del sistema en tiempo real. Y se incluyen tres LEDs debajo de la barra de prograso para representar cada sensor y cuando se activa

<img width="853" height="378" alt="imagen" src="https://github.com/user-attachments/assets/0f98affb-7d56-4620-b811-db6461c5cfd3" />

---

### 2.2 Variables del Programa

Las variables utilizadas en el programa `PLC_PRG` se declaran de la siguiente manera:
```pascal
iLevel      : INT := 0;      (* Nivel actual del tanque, rango 0–100 *)
SensorBajo  : BOOL;          (* Activo cuando iLevel > 10 *)
SensorMedio : BOOL;          (* Activo cuando iLevel >= 60 *)
SensorAlto  : BOOL;          (* Activo cuando iLevel > 90 *)

xFill       : BOOL;          (* Switch de llenado desde la HMI *)
xDrain      : BOOL;          (* Switch de vaciado desde la HMI *)
fbTimer     : TON;           (* Temporizador para cadencia de actualización *)

xOverflow   : BOOL;          (* LED: tanque desbordando *)
xPerfect    : BOOL;          (* LED: nivel medio/normal *)
xLow        : BOOL;          (* LED: nivel bajo *)
xEmpty      : BOOL;          (* LED: tanque vacío *)
xError      : BOOL;          (* LED: combinación inválida de sensores *)
```

Las variables booleanas `SensorBajo`, `SensorMedio` y `SensorAlto` no representan entradas físicas, sino que son **derivadas internamente** a partir del valor numérico de `iLevel`, imitando el comportamiento de tres sensores de punto fijo ubicados en los umbrales 10, 60 y 90 respectivamente.

---

### 2.3 Diseño de la Lógica en Ladder (LD)

El programa se implementó en lenguaje **Ladder Diagram**, organizado en tres bloques funcionales principales: control del temporizador, actualización del nivel, y evaluación de estados.

#### 2.3.1 Temporizador de Cadencia

Para que el nivel no cambie instantáneamente sino de forma progresiva y controlada, se utiliza un bloque **TON** (temporizador con retardo a la conexión) configurado con un periodo de **100 ms**. El pulso de salida `fbTimer.Q` habilita la ejecución de los bloques de suma y resta en cada ciclo.
```
fbTimer.Q ──┤/├── [TON | IN: fbTimer.Q | PT: T#100MS] ──> Q, ET
```

<img width="340" height="153" alt="imagen" src="https://github.com/user-attachments/assets/097bb240-dda2-4663-a056-b94b87e402a8" />

#### 2.3.2 Control de Llenado y Vaciado

La actualización de `iLevel` se realiza mediante dos redes independientes, cada una protegida por una condición de límite para evitar desbordamiento numérico:

**Llenado (xFill activo):**
Se verifica que `iLevel < 100` usando un bloque **LT** antes de habilitar el bloque **ADD**, que suma 1 al valor actual de `iLevel`.
```
<img width="632" height="184" alt="imagen" src="https://github.com/user-attachments/assets/f2f4b6c1-7573-4789-b7be-1c6438b05f10" />
```

**Vaciado (xDrain activo):**
Se verifica que `iLevel > 0` usando un bloque **GT** antes de habilitar el bloque **SUB**, que resta 1 al valor actual de `iLevel`.
```
<img width="675" height="185" alt="imagen" src="https://github.com/user-attachments/assets/e2c50663-afaf-4e6a-ba6f-dcc35d5bf412" />
```

#### 2.3.3 Evaluación de los Sensores Virtuales

Una vez actualizado `iLevel`, se evalúan tres condiciones que simulan el estado de cada sensor físico:

| Variable | Condición | Umbral |
|----------|-----------|--------|
| `SensorBajo` | `iLevel > 10` | 10 |
| `SensorMedio` | `iLevel >= 60` | 60 |
| `SensorAlto` | `iLevel > 90` | 90 |

Cada condición se implementa con un bloque comparador (**GT** o **GE**) cuya salida se asigna directamente a la variable booleana correspondiente. Esto simula con fidelidad el comportamiento de un sensor discreto de punto fijo: apagado por debajo del umbral, encendido por encima.

<img width="1645" height="456" alt="imagen" src="https://github.com/user-attachments/assets/eb4cd24f-abec-4e55-8f9a-4a80821b0271" />

---

### 2.4 Lógica de Estados con Bloques AND

Con los tres sensores virtuales calculados, se evalúan las cinco posibles condiciones del sistema. Cada estado se implementa mediante un bloque **AND de tres entradas**, donde cada entrada corresponde al valor directo o negado de cada sensor, según la combinación que define ese estado.

La tabla de verdad que guía el diseño es la siguiente:

| SensorAlto | SensorMedio | SensorBajo | Estado | Variable |
|:----------:|:-----------:|:----------:|--------|----------|
| 1 | 1 | 1 | Desbordando | `xOverflow` |
| 0 | 1 | 1 | Nivel medio | `xPerfect` |
| 0 | 0 | 1 | Nivel bajo | `xLow` |
| 0 | 0 | 0 | Tanque vacío | `xEmpty` |
| Cualquier otra combinación | | | Error | `xError` |

Cada fila de estados válidos se implementa directamente:

- **`xOverflow`** → AND(SensorAlto, SensorMedio, SensorBajo)
- **`xPerfect`** → AND(NOT SensorAlto, SensorMedio, SensorBajo)
- **`xLow`** → AND(NOT SensorAlto, NOT SensorMedio, SensorBajo)
- **`xEmpty`** → AND(NOT SensorAlto, NOT SensorMedio, NOT SensorBajo)

Para las condiciones de error, se detectan las combinaciones físicamente imposibles y se activa `xError` si alguna de ellas es verdadera. Las combinaciones inválidas son aquellas donde un sensor superior está activo sin que los inferiores lo estén:

- SensorAlto=1, SensorMedio=0, SensorBajo=1
- SensorAlto=1, SensorMedio=1, SensorBajo=0
- SensorAlto=1, SensorMedio=0, SensorBajo=0
- SensorAlto=0, SensorMedio=1, SensorBajo=0

Cada una se implementa también con un bloque AND de tres entradas (con las negaciones correspondientes), y sus salidas se conectan a `xError` mediante bloques OR, de modo que cualquier combinación inválida activa el LED de error.

<img width="1652" height="360" alt="imagen" src="https://github.com/user-attachments/assets/71e80632-ef42-48da-bf86-b293ca0fa4db" />

---

### 2.5 Implementación de la HMI

La interfaz HMI se construyó dentro del mismo entorno CODESYS y se vinculó directamente a las variables del programa. Los elementos incluidos son:

- **Barra de progreso** vinculada a `iLevel`, con escala de 0.0 a 100.0, que representa visualmente el nivel actual del tanque.
- **Switch "Subir"** vinculado a `xFill`, que activa el llenado mientras está en posición ON.
- **Switch "Bajar"** vinculado a `xDrain`, que activa el vaciado mientras está en posición ON.
- **Tres indicadores circulares inferiores** vinculados a `SensorBajo`, `SensorMedio` y `SensorAlto`, ubicados aproximadamente en las posiciones 10, 60 y 90 de la barra, para mostrar qué sensores están activos en cada momento.
- **Cinco indicadores tipo LED** en el panel derecho, vinculados respectivamente a `xOverflow`, `xPerfect`, `xLow`, `xEmpty` y `xError`, con colores diferenciados para facilitar la lectura del estado del sistema.


<img width="953" height="586" alt="imagen" src="https://github.com/user-attachments/assets/2dbc4902-cdc6-41d5-b6d7-4ad6e6bf1ecc" />
---

### 2.6 Pruebas y Verificación

Para verificar el correcto funcionamiento del sistema se activaron los switches de la HMI y se observó el comportamiento de los indicadores a medida que `iLevel` variaba progresivamente. Se comprobaron los siguientes escenarios:

| Escenario | `iLevel` aprox. | Sensores activos | LED esperado |
|-----------|:-----------:|-----------------|--------------|
| Tanque vacío | 0–10 | Ninguno | `xEmpty` |
| Nivel bajo | 11–59 | SensorBajo | `xLow` |
| Nivel medio | 60–90 | SensorBajo, SensorMedio | `xPerfect` |
| Desbordando | 91–100 | Los tres | `xOverflow` |
| Error (simulado manualmente) | — | Combinación inválida | `xError` |

En todos los casos, el LED correspondiente se activó de forma exclusiva, confirmando que la lógica AND implementada cubre correctamente el espacio de estados del sistema. El LED de error no se activa durante la operación normal, ya que las combinaciones inválidas no pueden ocurrir cuando los sensores son derivados matemáticamente de una sola variable `iLevel`.