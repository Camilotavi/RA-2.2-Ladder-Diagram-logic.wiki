### Introducción

La automatización industrial ofrece una solución a estos problemas mediante el uso de sensores, controladores lógicos programables (PLC) e interfaces hombre-máquina (HMI). Estos sistemas permiten supervisar en tiempo real el estado de un tanque, generar alertas automáticas y actuar de forma autónoma ante condiciones anómalas, sin intervención humana directa.

El presente proyecto aborda precisamente este problema: diseñar e implementar un sistema automatizado de monitoreo de nivel para un tanque de líquido químico, utilizando herramientas representativas de la industria como **CODESYS** para la simulación con HMI, y **OpenPLC con Arduino** para la implementación física del controlador.

El alcance del presente trabajo abarca un entorno simulado en CODESYS donde se muestren metricas del nivel del tanque, botones para ajustar el nivel del tanque y componentes que muestren la activación de los sensores (activos cuando detecten liquido quimico abajo del tanque, a un nivel minimo, y en la cima del tanque) y que tambien muestras el estado del tanque (Vacío, nivel bajo, nivel minimo, nivel alto, y error en caso de que los sensores no hagan sentido); esto se explicará más a detalle más adelante. Además, se aplicará la misma logíca combinatoria en OPENPLC junto a un arduino que simule fisicamente la planta usando 3 pulsadores como sensores y 5 LEDs para dar retroalimentación del estado del tanque.

### Sensores de Nivel

Los sensores de nivel son dispositivos que detectan la presencia o ausencia de líquido en un punto específico dentro de un depósito. Estos simplemente reportan un estado binario: líquido presente (1) o ausente (0).

En este proyecto se emplean **tres sensores de nivel de punto fijo**, ubicados en posiciones estratégicas del tanque:

| Sensor | Posición | Descripción |
|--------|----------|-------------|
| S1 | Parte inferior | Detecta si hay líquido por encima del nivel mínimo absoluto |
| S2 | Parte media | Detecta si el nivel supera el punto medio del tanque |
| S3 | Parte superior | Detecta si el líquido está próximo al límite máximo |

Dado que los sensores están dispuestos verticalmente, existe una **restricción física fundamental**: si un sensor superior está activo, todos los sensores por debajo de él también deben estarlo obligatoriamente, pues el líquido llena el tanque desde abajo hacia arriba. Cualquier combinación que viole esta regla representa una condición de error en el sistema.

### Lógica de Estados del Sistema

A partir de las combinaciones válidas de los tres sensores, el sistema define cuatro estados operativos y un estado de error:

| S3 (alto) | S2 (medio) | S1 (bajo) | Estado | LED indicador |
|:---------:|:----------:|:---------:|--------|---------------|
| 0 | 0 | 0 | Tanque vacío | LED 1 |
| 0 | 0 | 1 | Nivel bajo | LED 2 |
| 0 | 1 | 1 | Nivel medio | LED 3 |
| 1 | 1 | 1 | Desbordando | LED 4 |
| Cualquier otra combinación | — | — | Error de sensor | LED 5 |

Las combinaciones inválidas son aquellas físicamente imposibles, como S3 activo con S1 inactivo, o S2 activo con S1 inactivo. Detectar estos casos es importante para identificar fallos en los sensores o en el cableado del sistema.
