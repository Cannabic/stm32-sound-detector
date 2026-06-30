<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [31 - Caracterización de Filtros (Transfer Function)](./00_sound_detector.md)


La pestaña **Transfer Function** es el laboratorio virtual del proyecto. Permite realizar barridos automatizados de frecuencia para caracterizar la respuesta de magnitud de los circuitos de acondicionamiento de señal (filtros analógicos) con una precisión instrumental.


## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Archivos de Referencia](#sec-1)
### <a id="indice-2"></a> [2. Inteligencia del Barrido (Adaptive Sweep)](#sec-2)
<a id="indice-2-1"></a> [2.1 Dinámica de Muestreo ($F_s$)](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Tiempos de Asentamiento (Settling Time)](#sec-2-2)<br>
### <a id="indice-3"></a> [3. Interfaz y Controles de Medida](#sec-3)
### <a id="indice-4"></a> [4. Analizador de Filtros (DSP Auto-Check)](#sec-4)
### <a id="indice-5"></a> [5. Finalización Limpia](#sec-5)

</div>

<a id="sec-1"></a>
## **[1. Archivos de Referencia](#indice-1)**
*   **Interfaz Python**: [`tab_transfer_function.py`](../../PySensor2/tabs/tab_transfer_function.py)
*   **Comandos Firmware (C)**:
    *   [`signal_commands.c`](../../Sensor13/Commands/Src/signal_commands.c): Generación de estímulo mediante el DAC.
    *   [`read_adc_command.c`](../../Sensor13/Commands/Src/read_adc_command.c): Cálculo del valor eficaz (RMS) en el dominio del tiempo.
    *   [`set_sampling_frequency_command.c`](../../Sensor13/Commands/Src/set_sampling_frequency_command.c): Control ágil del reloj de muestreo.

<a id="sec-2"></a>
## **[2. Inteligencia del Barrido (Adaptive Sweep)](#indice-2)**

A diferencia de un barrido convencional con frecuencia de muestreo ($F_s$) fija, este módulo implementa una **Política de Muestreo Adaptativo** que optimiza la relación entre velocidad de captura y precisión:

<a id="sec-2-1"></a>
### **[2.1 Dinámica de Muestreo ($F_s$)](#indice-2-1)**
En cada paso del barrido, Python recalcula el valor óptimo de $F_s$ basándose en dos criterios competitivos:
*   **Criterio de Nyquist**: $F_s \geq 2.2 \cdot f_{señal}$. Asegura que no haya aliasing y que la reconstrucción de la amplitud sea fiel.
*   **Criterio de Ventana (Velocidad)**: Se busca que en el buffer de 512 muestras quepan exactamente **5 ciclos** de la señal.
    $$F_s = \frac{512 \cdot f_{señal}}{5}$$
*   **Decisión**: El sistema elige el mayor de estos dos valores para garantizar la calidad sin sacrificar la velocidad, limitando el rango entre **100 Hz y 150 kHz**.

<a id="sec-2-2"></a>
### **[2.2 Tiempos de Asentamiento (Settling Time)](#indice-2-2)**
Para evitar medir transitorios tras cambiar la frecuencia o la amplitud, el sistema espera un tiempo de seguridad:
*   **Settling**: $T_{wait} = 2.0 \cdot (512 / F_s)$. Esto asegura que los filtros analógicos y el buffer del DMA se hayan vaciado de la señal anterior.
*   A frecuencias bajas (ej: 10 Hz), el sistema espera automáticamente más tiempo (~1 seg), mientras que a frecuencias altas es casi instantáneo.

<a id="sec-3"></a>
## **[3. Interfaz y Controles de Medida](#indice-3)**

*   **Configuración del Hardware**: Selección de canal ADC (1-4) y canal DAC (1-2). Selección de amplitud en *counts* (se recomienda 3-10 para evitar clipping).
*   **Definición del Sweep**: Rango de frecuencias (soporta hasta 60 kHz) y número de puntos (distribución logarítmica).
*   **Normalización**: 
    *   **Relativa (0 dB ref)**: Utiliza el primer punto medido como referencia. Ideal para ver la forma del filtro.
    *   **Absoluta (Vout/Vin)**: Utiliza la $V_{ref}$ (3.3V) y la resolución del ADC para calcular la ganancia real en tensión.

<a id="sec-4"></a>
## **[4. Analizador de Filtros (DSP Auto-Check)](#indice-4)**

El botón **Analyze filter** ejecuta un pipeline de post-procesamiento sobre la curva medida:

1.  **Identificación de Topología**: Compara los niveles de ganancia en los extremos de la banda frente al pico central para clasificar el filtro como **Pasa-Bajos, Pasa-Altos o Pasa-Banda**.
2.  **Extracción de Parámetros**:
    *   **Frecuencia Central ($f_c$)**: Punto de máxima ganancia.
    *   **Corte a -3 dB**: Interpolarización lineal para hallar las frecuencias exactas donde la potencia cae a la mitad ($G_{max} - 3dB$).
    *   **Ancho de Banda (BW)**: Diferencia entre las frecuencias de corte superior e inferior.
3.  **Superposición Gráfica**: Dibuja marcadores visuales (líneas punteadas y sombras verdes) sobre el gráfico para validar visualmente el análisis.

<a id="sec-5"></a>
## **[5. Finalización Limpia](#indice-5)**
Al terminar el barrido (o al pulsar Stop), la aplicación **obliga al microcontrolador** a volver a una frecuencia de muestreo estándar de **48,000 Hz**. Esto evita dejar el sistema en estados de overclock o muestreo ultra-lento que podrían afectar a otras pestañas.

---
*Nota de Seguridad: Debido al alto ancho de banda permitido (150kHz), asegúrese de que el firmware esté actualizado para evitar errores de rango.*

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 26/04/2026
*   **Estado:** Formateado según metodología

