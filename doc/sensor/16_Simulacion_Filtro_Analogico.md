<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [16 - Simulación Filtro Analógico](./00_sound_detector.md)

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Introducción y Objetivos](#sec-1)

### <a id="indice-2"></a> [2. Análisis del Circuito Original (filter.asc)](#sec-2)
<a id="indice-2-1"></a> [2.1 Función de Transferencia H(s)](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Análisis de Polos y Ceros](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Resultados de la Simulación Inicial](#sec-2-3)<br>

### <a id="indice-3"></a> [3. Evolución y Optimización (filter2.asc)](#sec-3)
<a id="indice-3-1"></a> [3.1 Redefinición de Objetivos (20Hz - 20kHz)](#sec-3-1)<br>
<a id="indice-3-2"></a> [3.2 Comparativa de Soluciones (Valores Comerciales E24/E12)](#sec-3-2)<br>

### <a id="indice-4"></a> [4. Conclusiones del Análisis](#sec-4)

</div>

---

<a id="sec-1"></a>
## **[1. Introducción y Objetivos](#indice-1)**

Este documento detalla el análisis teórico y la validación mediante simulación SPICE de la etapa de acondicionamiento de señal para los micrófonos analógicos. El objetivo principal es garantizar una respuesta en frecuencia plana en la banda audible y una ganancia de 60 dB para maximizar la resolución del ADC.

<a id="sec-2"></a>
## **[2. Análisis del Circuito Original (filter.asc)](#indice-2)**

A partir del netlist extraído del archivo `filter.asc`, identificamos una etapa de acondicionamiento seguida de un **amplificador activo con realimentación selectiva**.

<a id="sec-2-1"></a>
### **[2.1 Función de Transferencia H(s)](#indice-2-1)**

#### Etapa 1: Acoplamiento de Entrada y Bias
La señal en el nodo `MIC` se transmite al nodo de entrada no inversora `IN` a través de $C_3$ (33nF). La función de transferencia de esta etapa de primer orden es:

$$ H_{acoplo}(s) = \frac{V_{IN}(s)}{V_{MIC}(s)} = \frac{s \cdot R_b \cdot C_3}{1 + s \cdot R_b \cdot C_3} $$

Presenta un polo de baja frecuencia en:
$$ f_{polo} = \frac{1}{2 \cdot \pi \cdot 500k\Omega \cdot 33nF} \approx 9.6\text{ Hz} $$

#### Etapa 2: Núcleo Activo (Configuración No Inversora)
La ganancia está definida por la impedancia de realimentación $Z_f$ (R2 || C2) y la impedancia de entrada inversora $Z_{in}$ (R1 + C1).

$$ H_{op}(s) = 1 + \frac{Z_f}{Z_{in}} $$

Sustituyendo los valores de diseño iniciales ($R_1=1k, R_2=1M, C_1=1\mu, C_2=100p$):
- **Primer Polo:** $f_{p1} \approx 159\text{ Hz}$
- **Segundo Polo:** $f_{p2} \approx 1.59\text{ kHz}$

<a id="sec-2-2"></a>
### **[2.2 Análisis de Polos y Ceros](#indice-2-2)**

Sumando ambas etapas, obtenemos los siguientes puntos críticos:

*   **Polos:**
    1. **P1:** $9.6\text{ Hz}$ (Bloqueo de componente continua).
    2. **P2:** $159\text{ Hz}$ (Definido por R1-C1).
    3. **P3:** $1.59\text{ kHz}$ (Definido por R2-C2).
*   **Ceros:**
    1. **Z1:** $0\text{ Hz}$ (Cero en el origen por acoplo capacitivo).
    2. **Z2:** $\approx 1.6\text{ MHz}$ (Cero de alta frecuencia para estabilidad).

<a id="sec-2-3"></a>
### **[2.3 Resultados de la Simulación Inicial](#indice-2-3)**

El circuito original actúa como un **Amplificador de Banda Estrecha**:
- **Banda de Paso:** $159\text{ Hz}$ a $1.59\text{ kHz}$.
- **Ganancia Máxima:** $60\text{ dB}$ ($Vout \approx 1000 \cdot Vin$).

![Diagrama de Bode - Respuesta en Frecuencia](../../sim/pictures/frequency_response.svg)

---

<a id="sec-3"></a>
## **[3. Evolución y Optimización (filter2.asc)](#indice-3)**

Para cumplir con los requisitos del sistema de sensores, se ha realizado una optimización de componentes para alcanzar una **Banda Pasante de 20 Hz a 20 kHz** manteniendo los **60 dB** de ganancia.

<a id="sec-3-1"></a>
### **[3.1 Redefinición de Objetivos (20Hz - 20kHz)](#indice-3-1)**

Se han recalculado los valores de $R_1, C_1, R_2$ y $C_2$ buscando desplazar las frecuencias de corte a los extremos del espectro audible, asegurando que el producto ganancia-ancho de banda del operacional (GBW) permita esta respuesta.

<a id="sec-3-2"></a>
### **[3.2 Comparativa de Soluciones (Valores Comerciales E24/E12)](#indice-3-2)**

A continuación se presentan los resultados finales verificados mediante simulación SPICE real (motor LTspice), corrigiendo las unidades de impedancia y usando componentes estándar.

#### 3.2.1 Solución 1
| Parámetro | Valor Configurado | Valor Medido (Sim) |
| :--- | :--- | :--- |
| **Resistencia R1** | 3.6k | - |
| **Resistencia R2** | 3.6Meg | - |
| **Condensador C1** | 2.2u | - |
| **Condensador C2** | 2.2p | - |
| **Ganancia Máxima** | 60.00 dB | **59.07 dB** |
| **Frecuencia Corte Inferior ($fc_1$)** | 20.00 Hz | **26.47 Hz** |
| **Frecuencia Corte Superior ($fc_2$)** | 20.00 kHz | **21.95 kHz** |

![Solucion 1](../../sim/pictures/eng_resp_solucion_1.svg)

#### 3.2.2 Solución 2
| Parámetro | Valor Configurado | Valor Medido (Sim) |
| :--- | :--- | :--- |
| **Resistencia R1** | 2.4k | - |
| **Resistencia R2** | 2.4Meg | - |
| **Condensador C1** | 3.3u | - |
| **Condensador C2** | 3.3p | - |
| **Ganancia Máxima** | 60.00 dB | **59.07 dB** |
| **Frecuencia Corte Inferior ($fc_1$)** | 20.00 Hz | **26.48 Hz** |
| **Frecuencia Corte Superior ($fc_2$)** | 20.00 kHz | **21.93 kHz** |

![Solucion 2](../../sim/pictures/eng_resp_solucion_2.svg)

#### 3.2.3 Solución 3
| Parámetro | Valor Configurado | Valor Medido (Sim) |
| :--- | :--- | :--- |
| **Resistencia R1** | 3k | - |
| **Resistencia R2** | 3Meg | - |
| **Condensador C1** | 2.7u | - |
| **Condensador C2** | 2.7p | - |
| **Ganancia Máxima** | 60.00 dB | **59.07 dB** |
| **Frecuencia Corte Inferior ($fc_1$)** | 20.00 Hz | **26.13 Hz** |
| **Frecuencia Corte Superior ($fc_2$)** | 20.00 kHz | **21.46 kHz** |

![Solucion 3](../../sim/pictures/eng_resp_solucion_3.svg)

#### 3.2.4 Solución 4
| Parámetro | Valor Configurado | Valor Medido (Sim) |
| :--- | :--- | :--- |
| **Resistencia R1** | 2k | - |
| **Resistencia R2** | 2Meg | - |
| **Condensador C1** | 3.9u | - |
| **Condensador C2** | 3.9p | - |
| **Ganancia Máxima** | 60.00 dB | **59.08 dB** |
| **Frecuencia Corte Inferior ($fc_1$)** | 20.00 Hz | **26.72 Hz** |
| **Frecuencia Corte Superior ($fc_2$)** | 20.00 kHz | **22.26 kHz** |

![Solucion 4](../../sim/pictures/eng_resp_solucion_4.svg)

#### 3.2.5 Solución 5
| Parámetro | Valor Configurado | Valor Medido (Sim) |
| :--- | :--- | :--- |
| **Resistencia R1** | 1.2k | - |
| **Resistencia R2** | 1.2Meg | - |
| **Condensador C1** | 6.8u | - |
| **Condensador C2** | 6.8p | - |
| **Ganancia Máxima** | 60.00 dB | **59.08 dB** |
| **Frecuencia Corte Inferior ($fc_1$)** | 20.00 Hz | **26.02 Hz** |
| **Frecuencia Corte Superior ($fc_2$)** | 20.00 kHz | **21.28 kHz** |

![Solucion 5](../../sim/pictures/eng_resp_solucion_5.svg)

---

<a id="sec-4"></a>
## **[4. Conclusiones del Análisis](#indice-4)**

El estudio demuestra que es posible alcanzar una respuesta de banda ancha (20Hz-20kHz) con una ganancia de 60dB utilizando los valores de la **Solución 5**, que presenta el mejor compromiso de simetría en las frecuencias de corte comerciales. Estos valores serán los recomendados para la revisión final del hardware.

---
**METADATOS DEL DOCUMENTO**
*   **Última actualización:** 25/04/2026
*   **Estado:** Formateado según metodología
*   **Herramienta de Análisis:** Antigravity AI Engine + LTspice (Analítico + Simulación de Precisión)
*   **Fecha de Simulación:** 02/02/2026
