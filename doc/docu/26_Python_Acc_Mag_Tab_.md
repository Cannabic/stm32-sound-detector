<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# Pestaña: Instrumentación Inercial (ACC/MAG)

[Volver al Mapa Maestro](./00_sound_detector.md)

<a id="indice"></a>
## Índice

### Rol y función del acelerómetro y magnetómetro en la arquitectura del sistema.

<a id="indice-sistema-1"></a>
- **[1. Marco del Sistema Global](#1-marco-del-sistema-global)**
  - **[1.1 Arquitectura general del sistema de localización sonora](#11-arquitectura-general-del-sistema-de-localización-sonora)**
  - **[1.2 Limitación intrínseca del DOA relativo](#12-limitación-intrínseca-del-doa-relativo)**
  - **[1.3 Necesidad de referencia global](#13-necesidad-de-referencia-global)**

<a id="indice-sistema-2"></a>
- **[2. Sistema de Coordenadas y Referencias](#2-sistema-de-coordenadas-y-referencias)**
  - **[2.1 Sistema de referencia del sensor (Body Frame – B)](#21-sistema-de-referencia-del-sensor-body-frame--b)**
  - **[2.2 Sistema de referencia global (World Frame – W)](#22-sistema-de-referencia-global-world-frame--w)**
  - **[2.3 Convención angular y rango de representación](#23-convención-angular-y-rango-de-representación)**
  - **[2.4 Transformación entre marcos (B → W)](#24-transformación-entre-marcos-b--w)**

<a id="indice-sistema-3"></a>
- **[3. Función del Magnetómetro en el Proyecto](#3-función-del-magnetómetro-en-el-proyecto)**
  - **[3.1 Magnitud física medida](#31-magnitud-física-medida)**
  - **[3.2 Cálculo del Heading](#32-cálculo-del-heading)**
  - **[3.3 Rol en el sistema](#33-rol-en-el-sistema)**
  - **[3.4 Dependencias temporales](#34-dependencias-temporales)**

<a id="indice-sistema-4"></a>
- **[4. Integración Firmware (STM32G4)](#4-integración-firmware-stm32g4)**
  - **[4.1 Interfaz de adquisición (BSP / Driver)](#41-interfaz-de-adquisición-bsp--driver)**
  - **[4.2 Cálculo y normalización del heading](#42-cálculo-y-normalización-del-heading)**
  - **[4.3 Sincronización temporal con cálculo DOA](#43-sincronización-temporal-con-cálculo-doa)**
  - **[4.4 Protocolo y publicación de datos hacia la GUI](#44-protocolo-y-publicación-de-datos-hacia-la-gui)**
  - **[4.5 Configuración y calibración runtime](#45-configuración-y-calibración-runtime)**

<a id="indice-sistema-5"></a>
- **[5. Integración en la GUI Python (tab_acc_mag.py)](#5-integración-en-la-gui-python-tabaccmagpy)**
  - **[5.1 Recepción y parseo de tramas](#51-recepción-y-parseo-de-tramas)**
  - **[5.2 Representación del heading](#52-representación-del-heading)**
  - **[5.3 Integración con DOA relativo](#53-integración-con-doa-relativo)**
  - **[5.4 Modo debug y validación](#54-modo-debug-y-validación)**

<a id="indice-sistema-6"></a>
- **[6. Limitaciones y Consideraciones Técnicas](#6-limitaciones-y-consideraciones-técnicas)**
  - **[6.1 Sensibilidad a interferencias magnéticas](#61-sensibilidad-a-interferencias-magnéticas)**
  - **[6.2 Errores Hard-Iron y Soft-Iron](#62-errores-hard-iron-y-soft-iron)**
  - **[6.3 Limitaciones geométricas (inclinación)](#63-limitaciones-geométricas-inclinación)**
  - **[6.4 Resolución y ruido](#64-resolución-y-ruido)**
  - **[6.5 Impacto en el DOA absoluto](#65-impacto-en-el-doa-absoluto)**

<a id="indice-sistema-7"></a>
- **[7. Decisión de Diseño](#7-decisión-de-diseño)**
  - **[7.1 Justificación de incluir magnetómetro](#71-justificación-de-incluir-magnetómetro)**
  - **[7.2 Casos donde no aporta valor](#72-casos-donde-no-aporta-valor)**
  - **[7.3 Posible evolución futura: IMU completa + tilt compensation](#73-posible-evolución-futura-imu-completa--tilt-compensation)**
  - **[7.4 Consideración estratégica](#74-consideración-estratégica)**



### Implementación Firmware del acelerómetro, magnetómetro y cálculo de orientación/heading(STM32G4)

<a id="indice-firmware"></a>
<a id="indice-firmware-1"></a>
- **[1. Visión general: capas y flujo de datos](#accmag-fw-1)**

<a id="indice-firmware-2"></a>
- **[2. Bus I2C y low-level](#accmag-fw-2)**

<a id="indice-firmware-3"></a>
- **[3. Acelerómetro (LSM303AGR-ACC)](#accmag-fw-3)**
  <a id="indice-firmware-31"></a>
  - **[3.1 Inicialización](#accmag-fw-31)**
  <a id="indice-firmware-32"></a>
  - **[3.2 Lectura cruda](#accmag-fw-32)**
  <a id="indice-firmware-33"></a>
  - **[3.3 Lectura en g](#accmag-fw-33)**
  <a id="indice-firmware-34"></a>
  - **[3.4 Configuración runtime](#accmag-fw-34)**

<a id="indice-firmware-4"></a>
- **[4. Magnetómetro (LSM303AGR-MAG)](#accmag-fw-4)**
  <a id="indice-firmware-41"></a>
  - **[4.1 Inicialización](#accmag-fw-41)**
  <a id="indice-firmware-42"></a>
  - **[4.2 Lectura cruda](#accmag-fw-42)**
  <a id="indice-firmware-43"></a>
  - **[4.3 Configuración runtime](#accmag-fw-43)**

<a id="indice-firmware-5"></a>
- **[5. Cálculo de heading en firmware](#accmag-fw-5)**
  <a id="indice-firmware-51"></a>
  - **[5.1 Parámetros de calibración](#accmag-fw-51)**
  <a id="indice-firmware-52"></a>
  - **[5.2 Normalización y rango](#accmag-fw-52)**

<a id="indice-firmware-6"></a>
- **[6. Formato de tramas hacia la GUI](#accmag-fw-6)**

<a id="indice-firmware-7"></a>
- **[7. Consideraciones y puntos a revisar](#accmag-fw-7)**


### Implementación de la GUI/pestaña de Python del acelerómetro, magnetómetro y visualización de la orientación/heading

<a id="indice-python"></a>
<a id="indice-python-1"></a>
- **[1. Visión general de la pestaña](#accmag-gui-1)**

<a id="indice-python-2"></a>
- **[2. Estructura del código (clases principales)](#accmag-gui-2)**
  <a id="indice-python-21"></a>
  - **[2.1 Canvas: estilo “instrument”, títulos internos, plots](#accmag-gui-21)**
  <a id="indice-python-22"></a>
  - **[2.2 AccMagTab: estado, buffers y lifecycle](#accmag-gui-22)**

<a id="indice-python-3"></a>
- **[3. UI / Layout](#accmag-gui-3)**
  <a id="indice-python-31"></a>
  - **[3.1 Barra de control (Start/Stop/Clear, Interval)](#accmag-gui-31)**
  <a id="indice-python-32"></a>
  - **[3.2 Selectores de envío (ReadAcc_g/ReadMag/ReadHead)](#accmag-gui-32)**
  <a id="indice-python-33"></a>
  - **[3.3 Consola de salida filtrada (QPlainTextEdit)](#accmag-gui-33)**

<a id="indice-python-4"></a>
- **[4. Buffers de datos y límites (deque maxlen=300)](#accmag-gui-4)**

<a id="indice-python-5"></a>
- **[5. Timer y modelo de adquisición (QTimer -> _tick_send)](#accmag-gui-5)**

<a id="indice-python-6"></a>
- **[6. Recepción serie y filtrado de consola (on_serial_data)](#accmag-gui-6)**

<a id="indice-python-7"></a>
- **[7. Parser del acelerometro/magnetometro/heading](#accmag-gui-7)**

<a id="indice-python-8"></a>
- **[8. Conversión de unidades en GUI](#accmag-gui-8)**
  <a id="indice-python-81"></a>
  - **[8.1 ACC raw->g (tabla + _acc_raw_to_g)](#accmag-gui-81)**
  <a id="indice-python-82"></a>
  - **[8.2 MAG raw->Gauss (_mag_raw_to_gauss)](#accmag-gui-82)**

<a id="indice-python-9"></a>
- **[9. Refresco de plots (cuándo se llama a cada plot_*)](#accmag-gui-9)**

<a id="indice-python-10"></a>
- **[10. Diálogos de configuración y comandos a firmware](#accmag-gui-10)**
  <a id="indice-python-101"></a>
  - **[10.1 Magnetómetro: SetMag desde diálogo](#accmag-gui-101)**
  <a id="indice-python-102"></a>
  - **[10.2 Acelerómetro: SetAcc + mirror local de modo/FS](#accmag-gui-102)**

<a id="indice-python-11"></a>
- **[11. Manejo de errores / estado](#accmag-gui-11)**


<a id="indice-old-1"></a>
- **[Documentación Antigua (Ref)](#documentacion-antigua-ref)**

<br>
<br>

## [1. Marco del sistema global](#indice-sistema-1)

### 1.1 Arquitectura general del sistema de localización sonora

El sistema se basa en un array de micrófonos MEMS montados en una geometría conocida (en este caso, coplanares y separados 10 cm mediante la nueva caja). A partir de las señales capturadas, el firmware (STM32G4) extrae la información temporal/frecuencial necesaria y aplica un algoritmo de estimación DOA (Direction of Arrival), típicamente apoyado en TDOA (Time Difference of Arrival) entre canales.
Los resultados (ángulos, calidad/confianza, etc.) se publican hacia la interfaz Python, donde se visualizan y se registran.

### 1.2 Qué entrega el DOA “acústico” por sí solo

El algoritmo DOA calcula un ángulo relativo: la dirección de llegada del sonido respecto al sistema de referencia físico del array (ejes del PCB/caja).
Es decir, el “cero” del ángulo está definido por cómo has montado el array (por ejemplo, el eje X del PCB), no por una referencia externa.

### 1.3 Por qué hace falta una referencia global

Si el dispositivo rota o se monta con una orientación distinta, el mismo sonido (en el mundo real) producirá un ángulo relativo distinto.
Por eso, para pasar de “dirección respecto a mi placa” a “dirección respecto al mundo”, hace falta añadir una referencia de orientación absoluta (heading). Ahí es donde entra el magnetómetro: permite expresar el DOA en un marco global (Norte magnético como referencia primaria).

<br>

## [2. Sistema de Coordenadas y Referencias](#indice-sistema-2)

### 2.1 Sistema de referencia del sensor (Body Frame – B)

El sistema de localización sonora calcula el ángulo de llegada en el **sistema de referencia propio del dispositivo**, denominado *Body Frame (B)*.

Se define como:

- **Eje $X_B$**: eje longitudinal del array (definido mecánicamente en el PCB/caja).
- **Eje $Y_B$**: eje perpendicular en el plano del array.
- **Plano de estimación**: plano horizontal definido por la disposición coplanar de los micrófonos.

El algoritmo DOA entrega un ángulo:

$$\theta_{DOA\_B}$$

que representa la dirección de llegada del sonido **respecto al eje $X_B$**.

Este ángulo es estrictamente **relativo al dispositivo** y depende exclusivamente de la orientación mecánica del sistema.



### 2.2 Sistema de referencia global (World Frame – W)

Para expresar la dirección de llegada en términos absolutos se define un segundo sistema de referencia: el *World Frame (W)*.

Se adopta como referencia primaria:

- **Eje $X_W$**: Norte magnético.
- **Plano de cálculo**: plano horizontal terrestre.

En este sistema, el ángulo representa la dirección del sonido respecto al Norte magnético, independientemente de cómo esté orientado físicamente el dispositivo.



### 2.3 Transformación entre marcos (B → W)

El magnetómetro permite estimar el **heading magnético del dispositivo**:

$$\theta_{heading}$$

Este ángulo representa la orientación del eje $X_B$ respecto al Norte magnético.

La conversión de ángulo relativo a absoluto se realiza mediante:

$$\theta_{DOA\_W} = \theta_{DOA\_B} + \theta_{heading}$$

donde:

- $\theta_{DOA\_W}$ → dirección absoluta de la fuente sonora.
- $\theta_{DOA\_B}$ → dirección relativa calculada por el DOA.
- $\theta_{heading}$ → orientación global del dispositivo.

Se deberá aplicar una normalización angular al rango deseado (por ejemplo 0–360° o −180° a +180°) para mantener coherencia en la representación y transmisión de datos.

<br>

## [3. Función del Magnetómetro en el Proyecto](#indice-sistema-3)

### 3.1 Magnitud física medida

El magnetómetro mide el **vector del campo magnético terrestre** en el sistema de referencia del sensor (Body Frame).

La magnitud medida es:

$$\vec{B} = (B_x, B_y, B_z)$$

donde:

- $B_x$ → componente del campo magnético en el eje $X_B$  
- $B_y$ → componente en el eje $Y_B$  
- $B_z$ → componente en el eje $Z_B$  

Para la estimación del heading en un sistema coplanar horizontal, se utilizan principalmente las componentes $B_x$ y $B_y$.

### 3.2 Cálculo del Heading Magnético

El ángulo de orientación del dispositivo respecto al Norte magnético se calcula mediante:

$$\theta_{heading} = \text{atan2}(B_y, B_x)$$

La función $\text{atan2}$ garantiza:

- Correcta determinación del cuadrante.
- Continuidad angular en todo el rango.
- Evita ambigüedades asociadas a $\arctan(B_y / B_x)$.

El resultado se expresa en grados o radianes según la convención interna del sistema.

Es recomendable aplicar:

- Filtrado digital (media móvil o filtro IIR ligero).
- Normalización angular al rango seleccionado (0–360° o −180° a +180°).

### 3.3 Rol dentro del sistema de localización sonora

El magnetómetro **no interviene en el cálculo acústico DOA**.

Su función es exclusivamente:

- Proporcionar una referencia angular absoluta.
- Permitir la transformación del DOA relativo (Body Frame) al DOA absoluto (World Frame).
- Desacoplar orientación física del dispositivo y dirección real de la fuente sonora.

Sin magnetómetro, el sistema entrega:
- Dirección relativa respecto al eje del PCB.

Con magnetómetro, el sistema entrega:
- Dirección absoluta respecto al Norte magnético.

### 3.4 Dependencias temporales

Para evitar inconsistencias, el valor de $\theta_{heading}$ debe estar:

- Temporalmente alineado con el cálculo DOA.
- Actualizado con una frecuencia suficiente respecto a la dinámica de rotación del dispositivo.

En aplicaciones estáticas o de baja rotación, una tasa de actualización moderada es suficiente. En aplicaciones dinámicas, puede requerirse filtrado adicional o fusión con giróscopo.

<br>

## [4. Integración Firmware (STM32G4)](#indice-sistema-4)

### 4.1 Interfaz de adquisición I²C

El magnetómetro se integra en el STM32G4 mediante un bus digital **I²C** y se configura en el arranque del sistema.

Puntos clave de la integración:
- Inicialización del bus (clock, pull-ups si aplica, timeouts).
- Configuración del magnetómetro: rango, modo de medida, tasa de actualización (ODR) y filtros internos si existen.
- Lectura periódica de registros de campo magnético $B_x$, $B_y$, $B_z$.

> **Nota (ajustar a implementación):** Bus utilizado: I²C, dirección, ODR y modo exacto.

### 4.2 Preprocesado y filtrado del heading

A partir de las lecturas del magnetómetro se calcula el heading:

- $\theta_{heading} = \text{atan2}(B_y, B_x)$ (convención definida en Sección 2)
- Conversión a grados/radianes según formato interno

Recomendaciones de robustez:
- Suavizado mediante filtro IIR de primer orden o media móvil.
- Normalización angular al rango seleccionado (0–360° o −180° a +180°).
- Detección de lecturas inválidas (overflow, saturación o error de comunicación).

> **Nota (ajustar a implementación):** Tipo de filtro, constantes y rango final.

### 4.3 Sincronización con el cálculo DOA

Para combinar DOA relativo y heading sin introducir errores, es necesario asegurar consistencia temporal:

- Asociar a cada cálculo DOA un $\theta_{heading}$ cercano en tiempo.
- Estrategias típicas:
  - Capturar $\theta_{heading}$ justo antes/después del bloque de cálculo DOA.
  - Mantener un heading filtrado actualizado y usar el último valor válido.
  - (Opcional) Timestamp de ambas magnitudes y alineamiento por tiempo.

El objetivo es que:
- $\theta_{DOA\_B}$ (acústico) y $\theta_{heading}$ (orientación) pertenezcan al **mismo estado del sistema**.

### 4.4 Publicación de resultados (UART / USB)

El firmware expone:
- $\theta_{heading}$
- $\theta_{DOA\_B}$
- $\theta_{DOA\_W} = \theta_{DOA\_B} + \theta_{heading}$ (y normalización)

y opcionalmente:
- indicador de calidad / confianza del DOA
- estado/calidad del magnetómetro (calibrado, saturación, error de bus)
- timestamps

Estos datos se envían a la GUI Python mediante el canal de comunicación disponible (UART, USB).

> **Nota (ajustar a implementación):** Formato de trama, endianess, unidades y frecuencia de envío.

### 4.5 Consideraciones de rendimiento en STM32G4

El cálculo de $\text{atan2}$ y la normalización angular deben ejecutarse sin interferir con:
- captura ADC / DMA
- pipeline FFT/TDOA
- tareas RTOS (si aplica)

Se recomienda:
- realizar el cálculo del heading en una tarea de baja/mediana prioridad
- evitar bloqueos en I²C/SPI (timeouts razonables)
- minimizar el uso de printf en tiempo real

<br>

## [5. Integración en la GUI Python](#indice-sistema-5)

### 5.1 Recepción de datos desde el firmware

La GUI recibe los datos del magnetómetro y del heading a través del canal de comunicación serie (UART/USB), utilizando tramas delimitadas por:

[... ,END]

Ejemplos actuales:

- Lectura cruda:
  [ReadMag,x=<X>,y=<Y>,z=<Z>,END]

- Heading absoluto:
  [ReadHead,deg=<0..360),END]

La GUI debe:

- Parsear correctamente los campos.
- Validar la estructura de la trama.
- Gestionar posibles errores o respuestas incompletas.

### 5.2 Representación del heading

La pestaña de magnetómetro puede mostrar:

- Valor numérico del heading en grados.
- Indicador gráfico (por ejemplo, aguja tipo brújula).
- Evolución temporal (plot en tiempo real).

Es importante que la GUI respete:

- El rango angular definido en firmware (0–360°).
- La misma convención de sentido (horario/antihorario).

### 5.3 Integración con el DOA relativo

Una vez disponible:

- $\theta_{DOA\_B}$ (calculado por el algoritmo acústico)
- $\theta_{heading}$ (proporcionado por el magnetómetro)

La GUI puede:

1. Mostrar ambos valores por separado (modo debug).
2. Calcular y mostrar el DOA absoluto:
   
   $$\theta_{DOA\_W} = \theta_{DOA\_B} + \theta_{heading}$$

3. Normalizar el resultado al rango definido.

En una primera fase de integración, puede realizarse el cálculo en Python para depuración visual.  
En una fase posterior, el cálculo definitivo debería realizarse en firmware para garantizar coherencia temporal.

### 5.4 Modo Debug y Validación

Se recomienda mantener un modo de diagnóstico donde se visualicen simultáneamente:

- X, Y, Z crudos.
- Heading calculado.
- DOA relativo.
- DOA absoluto.

Esto permite:

- Verificar coherencia angular.
- Detectar saturaciones o perturbaciones magnéticas.
- Evaluar estabilidad del heading en reposo.

### 5.5 Sincronización y consistencia

Si el cálculo del DOA y el heading no están perfectamente alineados en tiempo, pueden aparecer pequeñas incoherencias visuales.

Para evitarlo:

- La GUI debe trabajar con el último conjunto consistente de datos.
- Opcionalmente, se puede añadir timestamp en firmware.
- Evitar mezclar datos de distintas ventanas temporales.

### 5.6 Estrategia recomendada de arquitectura

Durante la fase de desarrollo:
- Permitir cálculo del DOA absoluto tanto en firmware como en Python (comparación cruzada).

En versión estable:
- Realizar el cálculo definitivo en firmware.
- Usar la GUI únicamente como visualizador.

Esto evita discrepancias y simplifica la validación del sistema.

<br>

## [6. Limitaciones y Consideraciones Técnicas](#indice-sistema-6)

### 6.1 Sensibilidad a interferencias magnéticas

El magnetómetro mide el campo magnético terrestre, cuya magnitud típica es del orden de 25–65 µT.  
Cualquier perturbación local puede distorsionar significativamente la estimación del heading.

Fuentes típicas de error:

- Corrientes elevadas en pistas cercanas.
- Planos de masa extensos con retorno asimétrico.
- Tornillería o estructuras metálicas próximas.
- Altavoces o motores eléctricos.
- Campos magnéticos dinámicos.

En sistemas con electrónica de potencia (p.ej. inversores trifásicos), el magnetómetro puede volverse inutilizable si no se aísla físicamente del entorno perturbador.

### 6.2 Errores de tipo Hard-Iron y Soft-Iron

Los errores magnéticos se clasifican en:

#### Hard-Iron
Desplazamiento constante del campo medido debido a imanes permanentes o corrientes DC cercanas.

Efecto:
- Traslación del centro de la nube de puntos en el plano XY.

Corrección:
- Aplicación de offsets (como los ya presentes en el firmware).

#### Soft-Iron
Distorsión del campo causada por materiales ferromagnéticos que deforman las líneas de flujo.

Efecto:
- La circunferencia ideal se convierte en una elipse.
- Error angular dependiente de la orientación.

Corrección:
- Calibración elíptica (matriz 2x2 o 3x3).
- No implementada actualmente.

### 6.3 Limitaciones geométricas

El cálculo de heading con:

$$\theta_{heading} = \text{atan2}(B_y, B_x)$$

asume que el dispositivo está aproximadamente horizontal.

Si existe inclinación significativa:

- La componente $B_z$ introduce error.
- El heading deja de representar correctamente la orientación real.

Solución en sistemas avanzados:
- Uso de IMU completa (magnetómetro + acelerómetro).
- Compensación de inclinación (tilt compensation).

### 6.4 Resolución y ruido

Factores que afectan a la precisión angular:

- Resolución ADC interna del magnetómetro.
- Ruido térmico.
- Frecuencia de actualización (ODR).
- Filtrado digital aplicado.

El error angular típico en entornos no perturbados suele estar en el rango de ±1° a ±5°, dependiendo del sensor y calibración.

### 6.5 Impacto en el DOA absoluto

El error total en la dirección absoluta será:

$$Error_{total} \approx Error_{DOA\_relativo} + Error_{heading}$$

Por tanto:

- El magnetómetro no mejora el DOA.
- Puede degradar la dirección absoluta si no está correctamente calibrado.
- En entornos muy ruidosos magnéticamente puede ser preferible desactivar la referencia global.

<br>

## [7. Decisión de Diseño](#indice-sistema-7)

### 7.1 Justificación de incluir magnetómetro

La inclusión del magnetómetro en el sistema responde a la necesidad de transformar la estimación DOA relativa (Body Frame) en una dirección absoluta referenciada al entorno (World Frame).

Su incorporación permite:

- Desacoplar la orientación mecánica del dispositivo de la dirección real de la fuente sonora.
- Obtener dirección absoluta respecto al Norte magnético.
- Permitir georreferenciación futura del evento acústico.
- Facilitar integración con sistemas móviles (robot, dron, plataforma rotatoria).
- Hacer logging coherente de eventos en un marco común.

Desde el punto de vista arquitectónico, el magnetómetro convierte el sistema de:

> Detector de ángulo relativo

en

> Detector de dirección absoluta.

Esto amplía significativamente el potencial del sistema más allá de una simple estimación local.


### 7.2 Casos donde no aporta valor

El magnetómetro puede no aportar valor en los siguientes escenarios:

#### 7.2.1 Sistema fijo y orientación conocida
Si el dispositivo está permanentemente instalado con orientación mecánica definida y constante, el DOA relativo puede transformarse a absoluto mediante una calibración fija.

En este caso, el magnetómetro introduce complejidad innecesaria.

#### 7.2.2 Entornos magnéticamente perturbados
En presencia de:

- Electrónica de potencia.
- Motores eléctricos.
- Corrientes elevadas.
- Estructuras metálicas cercanas.

El error del heading puede superar la precisión del DOA acústico, degradando la calidad del resultado absoluto.

#### 7.2.3 Aplicaciones donde solo importa dirección relativa
En aplicaciones como:

- Seguimiento angular local.
- Beamforming adaptativo.
- Sistemas de orientación acústica cerrados.

La referencia absoluta puede no ser relevante.

#### 7.2.4 Requisitos de simplicidad o consumo
Eliminar el magnetómetro implica:

- Menor consumo energético.
- Menor complejidad firmware.
- Menor riesgo de errores de calibración.


### 7.3 Posible evolución futura: IMU completa + Tilt Compensation

La estimación actual del heading asume que el sistema está aproximadamente horizontal.

Si el dispositivo puede inclinarse:

- La componente $Z$ del campo magnético introduce error.
- El heading deja de representar correctamente la orientación en el plano horizontal.

Una evolución natural del sistema sería integrar:

- Acelerómetro (para estimar inclinación).
- Magnetómetro (para referencia norte).
- Opcionalmente giróscopo (para dinámica rápida).

Mediante fusión sensorial (por ejemplo, filtro complementario o filtro de Kalman), se podría:

- Implementar compensación de inclinación (tilt compensation).
- Obtener orientación 3D completa.
- Mejorar estabilidad en entornos dinámicos.
- Reducir ruido angular mediante filtrado predictivo.

Esto permitiría que el DOA absoluto fuese robusto incluso con inclinaciones significativas del dispositivo.


### 7.4 Consideración estratégica

La inclusión del magnetómetro no es estrictamente necesaria para el funcionamiento del DOA acústico, pero sí amplía el alcance del sistema hacia aplicaciones más avanzadas.

La decisión final debe ponderar:

- Complejidad vs valor añadido.
- Entorno de operación previsto.
- Requisitos de precisión absoluta.
- Evolución futura del proyecto.

El diseño actual permite mantener el magnetómetro como módulo desacoplado, pudiendo activarse, desactivarse o evolucionar sin alterar el núcleo del algoritmo DOA.



<a id="accmag-fw"></a>
[Índice Firmware](#indice-firmware) · [Índice General](#indice)
## [Implementación Firmware del acelerómetro, magnetómetro y cálculo de orientación/heading (STM32G4)](#indice-firmware)

<a id="accmag-fw-1"></a>
### [1. Visión general: capas y flujo de datos (Commands -> BSP -> Driver -> I2C)](#indice-firmware-1)

Esta sección documenta la implementación real (según código) del camino de datos ACC/MAG y del cálculo de heading.

**Capas y responsabilidades**
- **Commands (proyecto Sensor13)**: implementa comandos y el formateo de tramas bracket hacia la GUI.
  - ../../Sensor13/Commands/Src/accelerometer.c
  - ../../Sensor13/Commands/Src/magnetometer.c
- **BSP (placa STM32G473-Sensor)**: API estable para init/config/read del sensor (acc/mag) y acceso al bus.
  - ../../../../Drivers/BSP/STM32G473-Sensor/stm32g473_sensor_accelerometer.c
  - ../../../../Drivers/BSP/STM32G473-Sensor/stm32g473_sensor_magnetometer.c
  - ../../../../Drivers/BSP/STM32G473-Sensor/stm32g473_sensor.c (I2C + COMPASSACCELERO_IO_*)
- **Driver de componente (LSM303AGR)**: lectura/escritura de registros del sensor vía COMPASSACCELERO_IO_*.
  - ../../../../Drivers/BSP/Components/lsm303agr/lsm303agr.c
  - ../../../../Drivers/BSP/Components/lsm303agr/lsm303agr.h
- **Algoritmo heading**: cálculo atan2 y normalización a [0..360).
  - ../../Sensor13/Algorithm/Src/mag_calc.c

**Flujo típico**
1. GUI envía comando (p.ej. ReadAcc_g, ReadMag, ReadHead).
2. Sensor13/Commands llama a BSP_* para leer/configurar.
3. BSP_* delega al driver Lsm303agrDrv / Lsm303agrMagDrv.
4. El driver de componente accede por I2C (HAL) y devuelve muestras.
5. El comando formatea la trama bracket y la publica por puts_usb(...).

<a id="accmag-fw-2"></a>
### [2. Bus I2C y low-level (COMPASSACCELERO_IO_*, I2C1_*)](#indice-firmware-2)

La comunicación con el LSM303AGR se realiza por I2C mediante HAL, encapsulado en la BSP.

**IO del componente**
- El driver lsm303agr.c utiliza:
  - COMPASSACCELERO_IO_Init()
  - COMPASSACCELERO_IO_Write(DeviceAddr, RegisterAddr, Value)
  - COMPASSACCELERO_IO_Read(DeviceAddr, RegisterAddr)
- Implementación (placa): ../../../../Drivers/BSP/STM32G473-Sensor/stm32g473_sensor.c.

**I2C (HAL)**
- Inicialización: I2C1_Init() configura I2cHandle (modo 7-bit, filtros analógico/digital) y aplica Timing = 0x00805C87.
- Acceso a registros: I2C1_ReadData / I2C1_WriteData usan HAL_I2C_Mem_Read / HAL_I2C_Mem_Write.
- Recuperación de error: si HAL devuelve error, se llama a I2C1_Error() que reinicializa el bus.

**Direcciones del componente**
- Definidas en lsm303agr.h:
  - ACC_I2C_ADDRESS = 0x32
  - MAG_I2C_ADDRESS = 0x3C

<a id="accmag-fw-3"></a>
### [3. Acelerómetro (LSM303AGR-ACC)](#indice-firmware-3)

APIs principales:
- BSP: BSP_ACCELERO_Init, BSP_ACCELERO_Config, BSP_ACCELERO_GetXYZ, BSP_ACCELERO_GetXYZ_g.
- Commands: ReadAcc, ReadAcc_g, SetAcc (y wrappers de consola asociados).

<a id="accmag-fw-31"></a>
#### [3.1 Inicialización (BSP_ACCELERO_Init)](#indice-firmware-31)

Archivo: ../../../../Drivers/BSP/STM32G473-Sensor/stm32g473_sensor_accelerometer.c.

Comportamiento:
- Detecta el componente con Lsm303agrDrv.ReadID() == I_AM_LSM303AGR.
- Selecciona el driver: AccelerometerDrv = &Lsm303agrDrv.
- Aplica una configuración por defecto (ODR, ejes, FS, BDU, endianness, high-resolution) empaquetando registros de control y llamando a AccelerometerDrv->Init(ctrl).
- Configura el filtro (HPF) con AccelerometerDrv->FilterConfig(...).

Inicialización desde Commands (indicador visual por LED):
- Init_Accelerometer() en ../../Sensor13/Commands/Src/accelerometer.c llama a BSP_ACCELERO_Init() y hace blink de LED0 según éxito/fracaso.

<a id="accmag-fw-32"></a>
#### [3.2 Lectura cruda (BSP_ACCELERO_GetXYZ -> ReadAcc)](#indice-firmware-32)

Lectura de muestra:
- BSP_ACCELERO_GetXYZ(int16_t *pDataXYZ) llama al método GetXYZ del driver del componente y devuelve cuentas crudas X/Y/Z.

Publicación hacia la GUI:
- ReadAcc() en ../../Sensor13/Commands/Src/accelerometer.c envía:
  - [ReadAcc,x=%d,y=%d,z=%d,END]\r\n

<a id="accmag-fw-33"></a>
#### [3.3 Lectura en g (BSP_ACCELERO_GetXYZ_g -> ReadAcc_g)](#indice-firmware-33)

Objetivo: enviar aceleración en unidades físicas (g) ya escaladas en firmware.

Lectura:
- BSP_ACCELERO_GetXYZ_g(float *pDataXYZ_g) delega en el método GetXYZ_g del driver.
- En el componente lsm303agr.c existe el hook LSM303AGR_AccReadXYZ_g(float *pG) (registrado en Lsm303agrDrv).

Publicación hacia la GUI:
- ReadAcc_g() en ../../Sensor13/Commands/Src/accelerometer.c envía:
  - [ReadAcc_g,x=%.3f,y=%.3f,z=%.3f,END]\r\n

<a id="accmag-fw-34"></a>
#### [3.4 Configuración runtime (BSP_ACCELERO_Config / SetAcc)](#indice-firmware-34)

Configuración runtime (BSP):
- BSP_ACCELERO_Config(odr_hz, fs_g, mode, hpf_en, hpf_cut) permite modificar ODR, full-scale, modo (low-power/normal/high-resolution) y HPF.
- Implementación: ../../../../Drivers/BSP/STM32G473-Sensor/stm32g473_sensor_accelerometer.c.

Interfaz de comando:
- SetAcc(...) en ../../Sensor13/Commands/Src/accelerometer.c llama a BSP_ACCELERO_Config(...).
- El comando setacc_command valida/parsea argumentos (CSV) y publica ACK/ERR.

<a id="accmag-fw-4"></a>
### [4. Magnetómetro (LSM303AGR-MAG)](#indice-firmware-4)

APIs principales:
- BSP: BSP_MAGNETO_Init, BSP_MAGNETO_Config, BSP_MAGNETO_GetXYZ.
- Commands: ReadMag, ReadHead, SetMag (y wrappers de consola asociados).

<a id="accmag-fw-41"></a>
#### [4.1 Inicialización (BSP_MAGNETO_Init)](#indice-firmware-41)
#### [4.1 Inicialización (BSP_MAGNETO_Init)](#indice-firmware-41)

Archivo: ../../../../Drivers/BSP/STM32G473-Sensor/stm32g473_sensor_magnetometer.c.

Comportamiento:
- Detecta LSM303AGR vía Lsm303agrMagDrv.ReadID() == I_AM_LSM303AGR.
- Selecciona el driver: MagnetoDrv = &Lsm303agrMagDrv.
- Configuración por defecto: ODR + modo (continuo) en CFG_REG_A_M y opciones como LPF / offset cancellation en CFG_REG_B_M.
- Inicializa el bloque MAG llamando a MagnetoDrv->Init(config) (componente: LSM303AGR_MagInit(uint32_t) en lsm303agr.c).

Inicialización desde Commands (indicador visual por LED):
- Init_Magnetometer() en ../../Sensor13/Commands/Src/magnetometer.c llama a BSP_MAGNETO_Init() y hace blink de LED0 según éxito/fracaso.

<a id="accmag-fw-42"></a>
#### [4.2 Lectura cruda (BSP_MAGNETO_GetXYZ -> ReadMag)](#indice-firmware-42)

Lectura de muestra:
- BSP_MAGNETO_GetXYZ(int16_t *pDataXYZ) delega en MagnetoDrv->GetXYZ (componente: LSM303AGR_MagReadXYZ) y devuelve cuentas crudas X/Y/Z.

Publicación hacia la GUI:
- ReadMag() en ../../Sensor13/Commands/Src/magnetometer.c envía:
  - [ReadMag,x=%d,y=%d,z=%d,END]\r\n

<a id="accmag-fw-43"></a>
#### [4.3 Configuración runtime (BSP_MAGNETO_Config / SetMag)](#indice-firmware-43)

Configuración runtime (BSP):
- BSP_MAGNETO_Config(odr_hz, mode, lpf, offc, temp) ajusta:
  - ODR: 10/20/50/100 Hz
  - mode: 0=CONT, 1=SINGLE, 2=IDLE
  - lpf/offc/temp: flags
- Implementación: ../../../../Drivers/BSP/STM32G473-Sensor/stm32g473_sensor_magnetometer.c.

Interfaz de comando:
- SetMag(...) en ../../Sensor13/Commands/Src/magnetometer.c llama a BSP_MAGNETO_Config(...).
- ACK típico hacia GUI:
  - [SetMag,ok,ODR=%d,MODE=%d,LPF=%d,OFFC=%d,TEMP=%d,END]\r\n

<a id="accmag-fw-5"></a>
### [5. Cálculo de heading en firmware (ReadHead + calc_angle)](#indice-firmware-5)

El heading se calcula en firmware a partir de los ejes X/Y del magnetómetro (sin compensación de inclinación).

Ruta de código:
- Lectura + preprocesado + envío: ../../Sensor13/Commands/Src/magnetometer.c (ReadHead()).
- Conversión a ángulo: ../../Sensor13/Algorithm/Src/mag_calc.c (calc_angle()).

<a id="accmag-fw-51"></a>
#### [5.1 Parámetros de calibración (offsets/factores)](#indice-firmware-51)

La calibración usada por ReadHead() es una corrección simple (offset + factor) aplicada a X/Y antes del atan2.

Variables globales:
- Definidas en ../../Sensor13/Commands/Src/magnetometer.c e identificadas en ../../Sensor13/Commands/Inc/magnetometer.h:
  - sin_offset, cos_offset
  - sin_factor, cos_factor

Aplicación:
- sin_val = (mag_x + sin_offset) * sin_factor
- cos_val = (mag_y + cos_offset) * cos_factor

<a id="accmag-fw-52"></a>
#### [5.2 Normalización y rango (0..360)](#indice-firmware-52)

La función calc_angle(int32_t sin_val, int32_t cos_val):
- Satura entradas a [-10000, 10000].
- Normaliza a flotante dividiendo por 10000.0f.
- Calcula atan2f(sin_f, cos_f) y convierte a grados.
- Normaliza a (0, 360) (si negativo suma 360).
- Devuelve ERROR_VALUE = 1000 si sin_val == 0 && cos_val == 0.

Publicación hacia la GUI:
- ReadHead() envía:
  - [ReadHead,deg=%lu,END]\r\n

<a id="accmag-fw-6"></a>
### [6. Formato de tramas hacia la GUI (bracket frames)](#indice-firmware-6)

Las tramas ACC/MAG se publican por consola USB/CDC mediante puts_usb(...) y están pensadas para parseo robusto.

Tramas principales (pestaña ACC/MAG):
- Acelerómetro crudo: [ReadAcc,x=<int>,y=<int>,z=<int>,END]
- Acelerómetro en g: [ReadAcc_g,x=<float>,y=<float>,z=<float>,END]
- Magnetómetro crudo: [ReadMag,x=<int>,y=<int>,z=<int>,END]
- Heading: [ReadHead,deg=<uint32>,END]
- ACK config MAG: [SetMag,ok,ODR=<int>,MODE=<int>,LPF=<0|1>,OFFC=<0|1>,TEMP=<0|1>,END]

Terminación:
- Todas las tramas anteriores se envían con \r\n.

<a id="accmag-fw-7"></a>
### [7. Consideraciones y puntos a revisar (IDs, saturaciones, errores)](#indice-firmware-7)

Puntos observados en el código actual (útiles como checklist antes de “cerrar” la pestaña):

- **ReadID del magnetómetro**: LSM303AGR_MagReadID() (en lsm303agr.c) lee el WHOAMI usando ACC_I2C_ADDRESS; conviene revisar si corresponde al bloque MAG (según datasheet del LSM303AGR).
- **Lectura duplicada en Read_Magnetometer**: en ../../Sensor13/Commands/Src/magnetometer.c se llama a BSP_MAGNETO_GetXYZ(buffer) y a LSM303AGR_MagReadXYZ(buffer); normalmente debería bastar con una.
- **Handling de ERROR_VALUE=1000**: si calc_angle devuelve 1000, la GUI debería tratarlo como “dato inválido” (o el firmware debería evitar publicarlo como heading válido).
- **Sin tilt compensation**: el heading asume plano horizontal; si hay inclinación, el error aumenta (alineado con las limitaciones descritas en el documento).
- **Saturación a ±10000**: la calibración (factores) debe elegirse pensando en el rango esperado para no “aplastar” la dinámica por clipping.

<br>

<a id="accmag-gui-1"></a>
## Implementación de la GUI/pestaña de Python del acelerómetro, magnetómetro y visualización de la orientación/heading

<a id="accmag-gui-1"></a>
### [1. Visión general de la pestaña](#indice-python-1)

Esta pestaña es, esencialmente, un “panel de instrumentación” para comprobar rápidamente que el acelerómetro, el magnetómetro y el cálculo de heading están vivos, entregan valores coherentes y, además, permiten tocar parámetros básicos sin salir de la GUI.

La idea práctica es que, en vez de mirar números sueltos en una consola, tengas tres gráficas pequeñas que se actualizan en tiempo real (ACC, MAG y Heading). Con eso puedes ver patrones (ruido, saturación, offsets, drift, cambios bruscos) mucho mejor que con texto, y te sirve tanto para depurar firmware como para validar el cableado/entorno de medida.

A nivel de comunicaciones, la pestaña funciona “a tirones” controlados: cada cierto tiempo (QTimer) envía comandos de lectura al STM32, y cuando llegan las respuestas en formato bracket, las parsea y refresca los instrumentos. Si te interesa ahorrar ancho de banda o centrarte en un sensor, puedes desactivar qué comandos se envían.

Resumen:

Archivo: [../../PySensor2/tabs/tab_acc_mag.py](../../PySensor2/tabs/tab_acc_mag.py)

Objetivo de la pestaña:
- Visualización en tiempo real (estilo “instrument”) de **ACC (g)**, **MAG (Gauss)** y **heading (deg)**.
- Configuración básica de ACC/MAG desde GUI (envío de SetAcc / SetMag al firmware).
- Consola local filtrada para mostrar únicamente mensajes relevantes.

Modelo de adquisición:
- Un QTimer periódico envía solicitudes al firmware (por defecto): ReadAcc_g, ReadMag, ReadHead.
- La recepción parsea tramas bracket tipo [CMD,k=v,k=v,...] y actualiza buffers/plots.

<a id="accmag-gui-2"></a>
### [2. Estructura del código (clases principales)](#indice-python-2)

Aquí conviene separar mentalmente “qué pinta” de “qué habla por serie”.

Por un lado tienes la clase Canvas, que es simplemente un contenedor de Matplotlib con un estilo consistente y tres funciones de dibujo (ACC, MAG y Heading). Su trabajo es dejar el gráfico limpio, con la misma estética, y redibujarlo cuando le pasas nuevas listas de valores.

Por otro lado está AccMagTab, que es la pestaña completa de PyQt: construye la UI, mantiene los buffers (deques), manda comandos periódicos al STM32 y recibe/parsea las tramas que vuelven. Cuando el parser consigue una muestra válida, AccMagTab actualiza el deque correspondiente y le pasa los datos al Canvas para que refresque.

Esta separación hace que el código sea más mantenible: si quieres cambiar el look&feel del instrumento tocas Canvas; si quieres cambiar el protocolo, el timer o el parseo, tocas AccMagTab.

Resumen:

El módulo define dos piezas principales:
- Canvas([FigureCanvas](../../PySensor2/tabs/tab_acc_mag.py#L41)): wrapper de Matplotlib con estilo común y métodos [plot_acc](../../PySensor2/tabs/tab_acc_mag.py#L88), [plot_mag](../../PySensor2/tabs/tab_acc_mag.py#L107), [plot_heading](../../PySensor2/tabs/tab_acc_mag.py#L126).
- [AccMagTab](../../PySensor2/tabs/tab_acc_mag.py#L144)(QWidget): pestaña completa (UI + buffers + TX/RX + parseo + diálogos de config).

Dependencias:
- PyQt5 (QWidget, layouts, botones, QTimer, señales/slots, diálogos).
- Matplotlib (FigureCanvasQTAgg, pyplot) para los instrumentos.
- collections.deque para buffers con longitud fija.

Acoplamiento con la app principal:
- Se asume que parent expone serial_manager (señal data_received) y serial_port (con .write(...) y .is_open).

<a id="accmag-gui-21"></a>
#### [2.1 Canvas: estilo “instrument”, títulos internos, plots](#indice-python-21)

Esta clase existe para que toda la parte “visual” tenga un único sitio donde vivir. Así evitas que AccMagTab se llene de detalles de Matplotlib (tamaños, grids, leyendas, títulos, etc.) y, además, te garantizas que los tres instrumentos se comportan igual.

La elección importante aquí es el título: en vez de usar el título estándar de Matplotlib (que puede cambiar márgenes y mover el layout), se dibuja una cajita de texto dentro del eje. Eso hace que, aunque el texto cambie o se refresque muchas veces por segundo, la UI no “salte” ni refluya.

El patrón de uso es siempre el mismo:
1) limpiar el eje,
2) trazar series,
3) aplicar estilo base,
4) dibujar título interno,
5) pintar leyenda,
6) llamar a draw().

Resumen:

Diseño:
- Crea fig/ax con tamaño fijo (figsize=(4.5, 2.6), dpi=100) para evitar cambios de layout.
- Aplica estilo base en _init_style() (grid, tamaño de ticks, tight_layout).
- Dibuja el título **dentro del eje** con _draw_title(...) para evitar “saltos” del layout al actualizar.

API de dibujo:
- [plot_acc](../../PySensor2/tabs/tab_acc_mag.py#L88)(ax, ay, az): limpia el eje, traza 3 señales y coloca leyenda.
- [plot_mag](../../PySensor2/tabs/tab_acc_mag.py#L107)(mx, my, mz): idem para magnetómetro.
- [plot_heading](../../PySensor2/tabs/tab_acc_mag.py#L126)(head): traza heading (1 señal).

<a id="accmag-gui-22"></a>
#### [2.2 AccMagTab: estado, buffers y lifecycle](#indice-python-22)

Esta clase es el “centro de control” de la pestaña: mantiene el estado necesario para que la adquisición y el dibujado sean fluidos, aunque el usuario empiece/pare la captura, cambie el intervalo o active/desactive canales (ACC, MAG, Heading). En lugar de recomputar todo a cada frame, el estado se va actualizando incrementalmente y los gráficos se refrescan con una ventana de datos reciente.

La idea clave es separar “lo que llega por serie” de “lo que se representa”. Para lo primero existe un buffer de texto (self.\_frame\_buf) que permite recomponer tramas bracket [...] aunque lleguen partidas o pegadas; para lo segundo, se usan deques con tamaño máximo (maxlen=300) que actúan como ring-buffer: guardan solo las últimas muestras y limitan memoria, manteniendo la UI responsiva.

Además, AccMagTab guarda constantes de conversión para pasar de unidades crudas a unidades “humanas” (por ejemplo, raw de magnetómetro a Gauss). Estas conversiones se aplican justo antes de almacenar/plotear, de forma que el resto de la UI trabaje siempre con valores ya escalados.

El ciclo de vida también está pensado para evitar estados incoherentes: se construye la UI en la inicialización, se conectan señales cuando el puerto serie ya existe (connect\_signals), y el envío periódico se delega a un QTimer que dispara \_tick\_send con el intervalo configurado. Las acciones start/stop/clear\_graphs se encargan de actualizar tanto el temporizador como los buffers y el estado visual.

Resumen:

Estado y buffers:
- Buffers de datos: acc_x/y/z, mag_x/y/z, head_deg como deque(maxlen=300).
- Buffer de stream serie: self._frame_buf (string) para recomponer tramas bracket incompletas.
- Constantes de conversión:
  - self._mag_gauss_per_lsb = 0.0015 (MAG raw -> Gauss).
  - Tabla self._acc_sens_mg_lsb y helpers para ACC raw -> g (solo si se usa ReadAcc).
- Timer: self.timer conectado a [\_tick\_send](../../PySensor2/tabs/tab_acc_mag.py#L499).

Ciclo de vida:
- [\_\_init\_\_](../../PySensor2/tabs/tab_acc_mag.py#L145) inicializa buffers/estado, construye la UI ([\_build\_ui](../../PySensor2/tabs/tab_acc_mag.py#L204)).
- [connect_signals](../../PySensor2/tabs/tab_acc_mag.py#L308)() engancha serial_manager.data_received a [on_serial_data](../../PySensor2/tabs/tab_acc_mag.py#L521) (se llama tras conectar el puerto).
- [start](../../PySensor2/tabs/tab_acc_mag.py#L461)()/[stop](../../PySensor2/tabs/tab_acc_mag.py#L472)()/[clear\_graphs](../../PySensor2/tabs/tab_acc_mag.py#L479)() controlan adquisición y estado.

<a id="accmag-gui-3"></a>
### [3. UI / Layout](#indice-python-3)

La pestaña está pensada como un “dashboard” de adquisición: en la parte superior concentra los controles que afectan al envío (arranque/parada, intervalo y qué señales pedir), y debajo presenta tres visualizaciones independientes para que puedas validar rápidamente si ACC, MAG y Heading se están actualizando con coherencia.

Esta separación en bloques ayuda en dos escenarios habituales: (1) depuración, cuando quieres desactivar canales y reducir ruido, y (2) validación visual, cuando buscas ver de un vistazo si hay saturación, offsets raros o una orientación que no corresponde con el movimiento físico del sensor.

Por último, la pestaña incluye una consola de salida “filtrada” para que el usuario vea únicamente mensajes relevantes del STM32 sin inundar la UI con logs generales. Así, la parte gráfica y la parte textual se complementan: una sirve para ver tendencias, la otra para confirmar que el protocolo/frames están llegando.

Resumen:

La UI se compone de:
- Título + fila de controles (botones, intervalo, checkboxes, estado).
- Tres canvases apilados (ACC, MAG, Heading).
- Consola QPlainTextEdit “STM32 Output” para mensajes filtrados.

<a id="accmag-gui-31"></a>
#### [3.1 Barra de control (Start/Stop/Clear, Interval)](#indice-python-31)

Esta barra agrupa lo que necesitas para “dirigir” la adquisición sin meterte en detalles internos: arrancar/parar el envío periódico, limpiar el histórico para empezar una captura “desde cero” y ajustar cada cuántos milisegundos se dispara el envío al STM32.

Start y Stop no solo activan o desactivan el temporizador; también sincronizan el estado visual (por ejemplo, el texto de estado) para que sea evidente si la pestaña está en modo adquisición o en reposo. Esto es importante cuando estás probando varios cambios (intervalo, configuración de ACC/MAG) y quieres evitar confusiones de “creo que está enviando, pero no”.

Clear está orientado a depuración: vacía buffers y deja las gráficas limpias, de forma que cualquier cambio que hagas a partir de ahí se vea inmediatamente sin arrastrar datos antiguos.

Por último, los botones de configuración (Mag/Acc) sirven como atajo para abrir los diálogos y enviar los comandos SetMag / SetAcc al firmware, sin tener que ir a otra pestaña o escribir comandos manualmente.

Resumen:

Botones:
- Start: arranca QTimer con el intervalo actual y actualiza status_label.
- Stop: detiene QTimer y actualiza botones/estado.
- Clear: limpia buffers y fuerza plots vacíos.
- Config Mag / Config Acc: abre diálogos y envía SetMag / SetAcc.

Intervalo:
- spin_interval en ms (rango 20..10000, default 1000).

<a id="accmag-gui-32"></a>
#### [3.2 Selectores de envío (ReadAcc_g/ReadMag/ReadHead)](#indice-python-32)

Estos checkboxes controlan, de forma muy directa, qué comandos se van a solicitar en cada “tick” del temporizador. En la práctica, son un selector de canales: puedes pedir solo acelerómetro, solo magnetómetro, solo heading o cualquier combinación.

Esto es útil porque no siempre quieres todo a la vez. Si estás comprobando el escalado del acelerómetro, puedes desactivar MAG y heading para reducir tráfico serie y evitar que la consola/plots se llenen de datos que no te interesan. Al revés, si estás ajustando el heading, puedes centrarte en ReadHead (o en ReadMag si estás revisando la señal base).

Resumen:

Checkboxes:
- chk_acc: si activo, envía ReadAcc_g.
- chk_mag: si activo, envía ReadMag.
- chk_head: si activo, envía ReadHead.

Esto permite desactivar canales para depuración (menos carga de bus/GUI).

<a id="accmag-gui-33"></a>
#### [3.3 Consola de salida filtrada (QPlainTextEdit)](#indice-python-33)

La consola está pensada para acompañar a los gráficos, no para sustituirlos. Sirve para ver rápidamente qué está llegando desde el STM32 y confirmar que el protocolo tiene sentido (por ejemplo, que realmente se están recibiendo frames de ReadAcc/ReadMag/ReadHead).

Para mantener la pestaña usable, no se imprime cualquier cosa: se filtran líneas y solo se muestran las que interesan para esta pantalla. Así evitas que mensajes de depuración u otros comandos “ensucien” la vista y te obliguen a buscar a mano entre cientos de líneas.

Resumen:

output_box:
- Read-only y con altura máxima (dashboard compacto).
- Filtrado en [on_serial_data](../../PySensor2/tabs/tab_acc_mag.py#L521): solo se imprime si el texto empieza por [ReadAcc, [ReadMag o [ReadHead.

<a id="accmag-gui-4"></a>
### [4. Buffers de datos y límites (deque maxlen=300)](#indice-python-4)

Los gráficos se alimentan de buffers tipo deque con un tamaño máximo fijo. Esto funciona como una “ventana deslizante”: siempre ves las últimas N muestras y, en cuanto llega una nueva, la más antigua se descarta automáticamente.

La ventaja práctica es doble: mantienes el consumo de memoria acotado y evitas que el render se vuelva lento con el tiempo. En una GUI que actualiza en tiempo real, este patrón suele ser más robusto que ir acumulando listas indefinidamente.

Cuando necesitas “empezar de cero” (por ejemplo, tras cambiar una configuración o durante una prueba), [clear\_graphs](../../PySensor2/tabs/tab_acc_mag.py#L479) vacía esos buffers y fuerza un refresco para que los plots queden limpios.

Resumen:

Buffers:
- maxlen=300 limita memoria y mantiene una ventana temporal reciente.
- Cada frame válido añade 1 muestra al deque correspondiente.

Reset:
- [clear\_graphs](../../PySensor2/tabs/tab_acc_mag.py#L479)() vacía todos los deques y llama a plot_* con listas vacías para limpiar el render.

<a id="accmag-gui-5"></a>
### [5. Timer y modelo de adquisición (QTimer -> _tick_send)](#indice-python-5)

La adquisición está basada en un temporizador (QTimer) que actúa como “metronomo” de la pestaña. Cada vez que vence el intervalo, se ejecuta \_tick\_send y se envían al STM32 los comandos correspondientes a los checkboxes activos.

Con este enfoque, la tasa de actualización la controla el usuario desde la UI (spin_interval). Si el intervalo es grande, tendrás menos carga y una actualización más lenta; si lo bajas, tendrás más fluidez, pero también más tráfico serie y más refrescos de gráficos.

La lógica está preparada para fallos típicos (puerto cerrado, desconexión, error de escritura): si falla el envío, se actualiza el estado y se detiene la adquisición para evitar bucles de error.

Resumen:

TX periódico:
- [start](../../PySensor2/tabs/tab_acc_mag.py#L461)() inicia self.timer con spin_interval.value().
- [\_tick\_send](../../PySensor2/tabs/tab_acc_mag.py#L499)() envía (según checkboxes) por serial_port.write(...):
  - b"ReadAcc_g\r\n", b"ReadMag\r\n", b"ReadHead\r\n"
- Si hay excepción de TX, actualiza estado y detiene la adquisición (stop()).

<a id="accmag-gui-6"></a>
### [6. Recepción serie y filtrado de consola (on_serial_data)](#indice-python-6)

La recepción está centralizada en [on_serial_data](../../PySensor2/tabs/tab_acc_mag.py#L521), que es el punto de entrada de todo lo que llega desde el puerto serie. Como el origen puede ser texto o bytes, primero se normaliza a string (decodificando en utf-8 e ignorando errores cuando procede).

A partir de ahí se hacen dos cosas en paralelo: por un lado, se alimenta la consola (pero solo con líneas relevantes para esta pestaña); por otro lado, se prepara el stream para el parser. Esto es importante porque en serie no hay garantía de que cada callback traiga “una trama completa”: pueden llegar trozos, varias tramas juntas o texto mezclado.

Por eso se concatena todo en un buffer (self.\_frame\_buf) y se extraen frames bracket completos [...] cuando aparecen, dejando el resto en espera para la siguiente recepción.

Resumen:

Entrada:
- [on_serial_data](../../PySensor2/tabs/tab_acc_mag.py#L521)(self, data: str) recibe del serial_manager.
- Si llega en bytes, decodifica con utf-8 ignorando errores.

Filtrado consola:
- Solo muestra líneas relevantes (prefijo [ReadAcc, [ReadMag, [ReadHead).

Buffering para parseo:
- Concatena todo en self._frame_buf y extrae tramas completas [...] aunque vengan partidas.

<a id="accmag-gui-7"></a>
### [7. Parser del acelerometro/magnetometro/heading](#indice-python-7)

La comunicación serie no garantiza que cada lectura te llegue “línea a línea” ni “frame a frame”. A veces llega media trama, a veces llegan dos tramas pegadas, y a veces llega ruido o texto intermedio. Por eso, en vez de intentar parsear directamente el string recibido, la pestaña acumula todo en un buffer (self.\_frame\_buf) y solo procesa cuando detecta una trama completa entre corchetes.

El proceso de extracción es deliberadamente simple: se busca el primer carácter '[' y, a partir de ahí, el siguiente ']'. Si existe ese par, lo que hay dentro se considera un frame completo y se manda al parser. Si no existe todavía el ']' (frame incompleto), se conserva el fragmento desde '[' para completarlo en la siguiente recepción y se descarta cualquier texto anterior (que normalmente es “basura” o logs que no siguen el formato bracket).

Una vez aislado el contenido interno, el parser asume un formato estilo CSV: el primer token es el nombre del comando (por ejemplo ReadAcc_g, ReadMag o ReadHead) y el resto son pares clave=valor separados por comas. Se recorren esos tokens, se separan por '=', y se intenta convertir el valor a número (float). Esto hace que tokens como END (que no tienen '=') simplemente se ignoren, y que cualquier valor no numérico no rompa el parseo.

Por último, se valida por “mínimos”: si el comando es ReadAcc_g o ReadMag, deben existir x, y, z; si el comando es ReadHead, debe existir deg. Cuando esos campos están, se actualiza el deque correspondiente y se refresca el gráfico asociado. De esta forma:
- la GUI no se cae si llegan mensajes incompletos o mezclados,
- se evitan updates “con datos a medias”,
- y cada visualización se actualiza solo cuando tiene un frame válido de su tipo.

Resumen:

Extracción de frames:
- Busca '[' y el siguiente ']' para obtener el contenido.
- Si hay frame incompleto, conserva desde '[' y descarta ruido previo.

Parseo:
- Formato esperado: CMD,k=v,k=v,...
- Convierte valores a float y normaliza keys a minúscula.
- Rutas manejadas:
  - ReadAcc_g: requiere x,y,z.
  - ReadMag: requiere x,y,z (luego convierte a Gauss en GUI).
  - ReadHead: requiere deg.
- Tokens no parseables (p.ej. END) se ignoran.

<a id="accmag-gui-8"></a>
### [8. Conversión de unidades en GUI](#indice-python-8)

La pestaña intenta que los plots muestren unidades útiles para el usuario. Idealmente, esa conversión debería estar resuelta “lo antes posible” en la cadena: si el firmware ya puede enviar aceleración en g, la GUI se limita a representar sin tener que conocer detalles de escala.

En cambio, para el magnetómetro se asume un enfoque mixto: el firmware envía valores crudos y la GUI aplica un factor de conversión a Gauss. Esto facilita ajustar/validar el escalado en un único punto del código de la pestaña, sin tocar el firmware durante iteraciones rápidas.

Resumen:

El diseño asume:
- ACC: idealmente el firmware envía **ya en g** (ReadAcc_g).
- MAG: el firmware envía crudo y la GUI convierte a Gauss.

<a id="accmag-gui-81"></a>
### [8.1 ACC raw->g (tabla + _acc_raw_to_g)](#indice-python-81)

Aunque el flujo normal es usar ReadAcc_g (aceleración ya convertida por firmware), el código contempla un “plan B”: si en algún momento decides pedir aceleración cruda, la GUI puede convertir a g usando una tabla de sensibilidad.

La conversión depende de cómo esté configurado el acelerómetro (modo y full-scale). Por eso existe un espejo de configuración local: cuando se aplica una configuración desde el diálogo, también se actualizan variables internas para que la fórmula de conversión use los mismos parámetros que el firmware.

Resumen:

Soporte opcional (para el caso de usar ReadAcc crudo):
- self._acc_sens_mg_lsb: tabla local de sensibilidad (mg/LSB) por modo (LP/Normal/HR) y full-scale (±2/4/8/16g).
- [\_acc\_raw\_to\_g](../../PySensor2/tabs/tab_acc_mag.py#L610)(arr): aplica mg_per_lsb/1000.0 para devolver g.

“Mirror” de configuración:
- [\_apply\_acc\_config](../../PySensor2/tabs/tab_acc_mag.py#L422)(...) actualiza self._acc_mode_str y self._acc_fs_str para que la conversión local coincida con lo configurado en firmware.

<a id="accmag-gui-82"></a>
### [8.2 MAG raw->Gauss (_mag_raw_to_gauss)](#indice-python-82)

Para el magnetómetro, la pestaña recibe las muestras en crudo y las escala a Gauss con un factor constante. Es una conversión lineal simple: cada valor raw se multiplica por un factor Gauss/LSB.

Esta decisión mantiene el firmware más “neutral” y deja el escalado en la capa de visualización. Si en el futuro cambias rango o calibración del magnetómetro, puedes ajustar ese factor (o la función de conversión) sin modificar el protocolo ni el parser.

Resumen:

Conversión:
- self._mag_gauss_per_lsb = 0.0015
- [\_mag\_raw\_to\_gauss](../../PySensor2/tabs/tab_acc_mag.py#L619)(arr): multiplica cada muestra por esa constante.

Uso:
- En [\_parse\_bracket\_frame](../../PySensor2/tabs/tab_acc_mag.py#L557), tras recibir ReadMag, convierte mag_x/y/z antes de llamar a [plot_mag](../../PySensor2/tabs/tab_acc_mag.py#L107)(...).

<a id="accmag-gui-9"></a>
### [9. Refresco de plots (cuándo se llama a cada plot_*)](#indice-python-9)

El refresco de gráficos se hace “por evento”: cuando llega un frame válido de un tipo, se actualiza únicamente el plot que corresponde a ese tipo. Esto mantiene la UI más ligera y hace que cada gráfico refleje exactamente la última información recibida para su canal.

En otras palabras, no hay un bucle que redibuje todo continuamente por su cuenta. La tasa de refresco queda acoplada al ritmo de llegada de datos (y, por tanto, al intervalo del temporizador y a la velocidad del enlace serie).

Resumen:

Actualización por evento:
- Cada frame válido actualiza su deque y refresca **solo** el canvas asociado:
  - ReadAcc_g -> acc_canv.[plot_acc](../../PySensor2/tabs/tab_acc_mag.py#L88)(...)
  - ReadMag -> mag_canv.[plot_mag](../../PySensor2/tabs/tab_acc_mag.py#L107)(...)
  - ReadHead -> head_canv.[plot_heading](../../PySensor2/tabs/tab_acc_mag.py#L126)(...)


Nota:
- No hay “rate limiting” adicional: la tasa de refresco está dominada por el intervalo del QTimer y la velocidad de llegada por serie.

<a id="accmag-gui-10"></a>
### [10. Diálogos de configuración y comandos a firmware](#indice-python-10)

La pestaña permite reconfigurar acelerómetro y magnetómetro “en caliente” desde la propia GUI, sin recompilar firmware ni cambiar defines. Para ello se abren diálogos con formularios (QFormLayout) que exponen los parámetros relevantes de cada sensor como combos.

Antes de enviar cualquier comando, se comprueba que el puerto serie esté disponible. Esto evita situaciones típicas (por ejemplo, abrir el diálogo sin haber conectado) y permite dar feedback inmediato al usuario mediante avisos o estado.

Resumen:

Se implementan dos diálogos QDialog con QFormLayout para configurar sensores en caliente.
Ambos validan conexión serie con [\_serial\_ok](../../PySensor2/tabs/tab_acc_mag.py#L625)() antes de enviar.

<a id="accmag-gui-101"></a>
### [10.1 Magnetómetro: SetMag desde diálogo](#indice-python-101)

En el caso del magnetómetro, el diálogo reúne los parámetros que más suelen tocarse durante pruebas (ODR, modo, filtros y compensaciones). La idea es que el usuario seleccione opciones “legibles” en la UI y el código las traduzca al comando SetMag con el formato esperado por el firmware.

Tras enviar, la pestaña actualiza el estado visual para confirmar que la acción se ha ejecutado, y cierra el diálogo si todo ha ido bien. Si hay fallo de puerto/envío, el usuario se queda en el diálogo y recibe el aviso correspondiente.

Resumen:

Flujo:
- [\_open\_mag\_config](../../PySensor2/tabs/tab_acc_mag.py#L315)() crea combos para ODR, Mode, LPF, Offset Cancel, Temperature Compensation.
- [\_apply\_mag\_config](../../PySensor2/tabs/tab_acc_mag.py#L405)(...) construye y envía:
  - SetMag:<odr>,<mode>,<lpf>,<offc>,<temp>\r\n
- Si el envío funciona, actualiza status_label y cierra el diálogo (dlg.accept()).

<a id="accmag-gui-102"></a>
### [10.2 Acelerómetro: SetAcc + mirror local de modo/FS](#indice-python-102)

El diálogo del acelerómetro sigue el mismo patrón, pero añade un detalle importante: algunos parámetros (como modo y full-scale) afectan a cómo interpretar valores crudos. Por eso, además de enviar SetAcc al firmware, la pestaña actualiza su “mirror” local para que futuras conversiones (si se usan) sean consistentes.

Esto evita errores sutiles del tipo “la UI convierte con una sensibilidad distinta a la configurada”, que darían plots aparentemente incorrectos aunque el hardware esté midiendo bien.

Resumen:

Flujo:
- [\_open\_acc\_config](../../PySensor2/tabs/tab_acc_mag.py#L360)() crea combos para ODR, FS, Mode, HPF Enable, HPF Cutoff.
- [\_apply\_acc\_config](../../PySensor2/tabs/tab_acc_mag.py#L422)(...) envía:
  - SetAcc:<odr>,<fs>,<mode_idx>,<hpf_en>,<hpf_cut>\r\n
- Además actualiza estado local:
  - self._acc_mode_str según mode_idx (LP/Normal/HR).
  - self._acc_fs_str a ±{2|4|8|16}g.

<a id="accmag-gui-11"></a>
### [11. Manejo de errores / estado](#indice-python-11)

En una herramienta de adquisición, los errores más comunes no suelen ser “bugs de cálculo”, sino problemas de conexión y de comunicación: puerto no abierto, desconexiones, fallos de escritura, frames corruptos o incompletos. Esta sección resume cómo la pestaña intenta ser tolerante a esos casos sin bloquear la UI.

La estrategia general es: comprobar puerto antes de acciones sensibles (arrancar, aplicar configuración), detener adquisición si el envío falla y, en recepción, no explotar ante ruido: si el valor no es numérico se ignora, y si la trama viene partida se acumula hasta completar.

Resumen:

Comprobación de conexión:
- [\_serial\_ok](../../PySensor2/tabs/tab_acc_mag.py#L625)() exige parent.serial_port no nulo y is_open == True.
- Si no hay puerto, muestra QMessageBox.warning(...) al arrancar o aplicar configs.

Errores en tiempo real:
- TX: en [\_tick\_send](../../PySensor2/tabs/tab_acc_mag.py#L499), cualquier excepción detiene la adquisición y muestra Status: TX Error ....
- Parseo: valores no numéricos se ignoran; frames incompletos se acumulan en self._frame_buf.

<br>

<a id="indice-old-1"></a>
## [Documentacion Antigua (Ref)](#indice-old-1)

La pestaña **ACC/MAG** proporciona una interfaz para la monitorización en tiempo real de los sensores inerciales integrados en la placa (específicamente el sensor **LSM303AGR**). Permite visualizar la aceleración, el campo magnético y el rumbo calculado (heading).

## Archivos de Referencia
*   **Interfaz Python**: [tab_acc_mag.py](../../PySensor2/tabs/tab_acc_mag.py)
*   **Comandos Acelerómetro (C)**: [accelerometer.c](../../Sensor13/Commands/Src/accelerometer.c)
*   **Comandos Magnetómetro (C)**: [magnetometer.c](../../Sensor13/Commands/Src/magnetometer.c)

## Capacidades de Monitorización

La interfaz está dividida en tres gráficos de estilo "instrumento" (mini-canvases) que se actualizan de forma asíncrona mediante un temporizador configurable.

### 1. Acelerómetro (3 Ejes)
*   **Comando**: ReadAcc_g
*   **Visualización**: Ejes X, Y, Z en unidades de **g** (fuerza de gravedad).
*   **Conversión**: El firmware realiza la conversión de cuentas raw a unidades físicas antes de enviar los datos.
*   **Utilidad**: Detección de inclinación, vibraciones o movimiento de la placa.

### 2. Magnetómetro (Compass)
*   **Comando**: ReadMag
*   **Visualización**: Ejes MX, MY, MZ en unidades de **Gauss**.
*   **Utilidad**: Medición del campo magnético terrestre o detección de imanes cercanos.

### 3. Rumbo (Heading)
*   **Comando**: ReadHead
*   **Visualización**: Ángulo absoluto [0..360°) en grados.
*   **Lógica**: Se calcula internamente en el microcontrolador aplicando una función atan2 sobre los ejes X e Y del magnetómetro, incluyendo factores de corrección (offset y factor de escala) para compensar distorsiones.

## Configuración Dinámica (Hardware)

A diferencia de otras pestañas, esta permite configurar el hardware del sensor sobre la marcha mediante diálogos dedicados:

| Parámetro      | Sensor | Descripción                                             |
| :------------- | :----- | :------------------------------------------------------ |
| **ODR**        | Ambos  | Tasa de salida de datos (Hz).                           |
| **Full Scale** | Accel  | Rango de escala (±2g, ±4g, ±8g, ±16g).                  |
| **HPF / LPF**  | Ambos  | Activación de filtros pasa-altos o pasa-bajos internos. |
| **Mode**       | Ambos  | Selección entre bajo consumo y alta resolución.         |

## Detalles del Protocolo (Bracket Frames)

Para asegurar la robustez frente a ruidos, los datos se envían en tramas cerradas con corchetes:
*   Ejemplo Accel: [ReadAcc_g,x=0.012,y=-0.045,z=1.002,END]
*   Ejemplo Heading: [ReadHead,deg=145,END]

Python utiliza un sistema de buffers para extraer estas tramas del flujo serie raw y evitar saltos visuales si llegan mensajes incompletos.

---
*Nota: Para obtener un rumbo preciso, es recomendable realizar una calibración previa de los ejes del magnetómetro mediante los factores de offset.*

---






