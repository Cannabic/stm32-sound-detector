<link rel="stylesheet" href="../../assets/metodologia/styles/a4-style.css">

# [10 - Pruebas y Problemas en Placa Indicator](./00_indicator.md)

Este documento registra el histórico de pruebas funcionales, problemas de diseño físico/eléctrico detectados durante el ensamblaje y las soluciones temporales o permanentes aplicadas en la placa STM32F103 Indicator.

---

## Índice

<div class="index-columns" style="column-count: 2; column-gap: 2.5rem; font-size: 0.92em;">

### <a id="indice-1"></a> [1. Contexto de las Pruebas](#sec-1)

### <a id="indice-2"></a> [2. Problemas Físicos y Mecánicos](#sec-2)
<a id="indice-2-1"></a> [2.1 Conflicto de Rutado del Bus USB en Caja](#sec-2-1)<br>
<a id="indice-2-2"></a> [2.2 Ausencia de Control de Apagado de Batería](#sec-2-2)<br>
<a id="indice-2-3"></a> [2.3 Sobrecalentamiento de U14 (TP4056X) y Parada del Sistema](#sec-2-3)<br>

</div>

---

<a id="sec-1"></a>
## **[1. Contexto de las Pruebas](#indice-1)**

Estas pruebas se están llevando a cabo sobre una tarjeta **STM32F103 Indicator** completamente montada en su respectiva caja y con todos sus componentes integrados, incluyendo por primera vez la batería de litio integrada. 

El objetivo es validar el funcionamiento autónomo del sistema en su encapsulado definitivo y estudiar la robustez física y eléctrica del conjunto.

---

<a id="sec-2"></a>
## **[2. Problemas Físicos y Mecánicos](#indice-2)**

<a id="sec-2-1"></a>
### **[2.1 Conflicto de Rutado del Bus USB en Caja](#sec-2-1)**

*   **Descripción del problema:**
    Durante el proceso de montaje final en la caja, se descubrió que con el diseño físico actual de la placa y del envolvente, no es posible realizar la conexión del cable USB de forma correcta y limpia. 
    
    La entrada física para el cable USB se localiza en la **parte inferior** de la caja, mientras que los terminales de conexión y pistas para soldar el bus USB en el PCB se encuentran en la **parte superior**. Al estar todos los componentes instalados y el espacio interno muy ajustado (especialmente por la presencia de la batería), no existe un canal o espacio físico libre por donde pasar los hilos de conexión de abajo a arriba de manera segura.

*   **Solución / Modificación física realizada:**
    Para solventar temporalmente este problema de espacio y poder continuar con las pruebas del prototipo completo con batería, se realizó la siguiente modificación manual:
    1. Se localizó una zona del PCB completamente libre de componentes, pistas y planos de cobre internos/externos.
    2. Se realizó una perforación física en esa zona utilizando un taladro.
    3. Se pasaron los conductores del cable USB procedentes de la entrada inferior a través de dicho orificio para llevarlos directamente a la zona superior del PCB, donde se soldaron finalmente a las conexiones del bus USB.

*   **Impacto para futuras revisiones de hardware:**
    *   Rediseñar la caja para que la entrada del cable USB se alinee con los pads de soldadura en el PCB, o bien reubicar los pads de soldadura/conector USB en la parte inferior del PCB para acortar y simplificar el camino de conexión.
    *   En caso de mantener el diseño actual, formalizar el orificio de paso (*cutout* o *thru-hole* no metalizado) en el diseño de fabricación del PCB con los aislamientos adecuados en todas las capas.

---

<a id="sec-2-2"></a>
### **[2.2 Ausencia de Control de Apagado de Batería](#sec-2-2)**

*   **Descripción del problema:**
    Una vez instalada la batería y completado el montaje de la placa en la caja, se observó que el circuito permanece encendido indefinidamente y no hay forma de apagarlo por software o hardware sin que la batería se agote por completo. El diseño original no incluye un interruptor físico ni una línea de control que permita interrumpir el paso de corriente desde la batería hacia el circuito cuando este se encuentra alojado en la caja.
    
    *Nota:* La alimentación procedente del bus USB no presenta este problema, ya que puede desconectarse físicamente desenchufando el cable correspondiente.

*   **Solución / Modificación física realizada:**
    Para posibilitar el apagado del dispositivo de forma manual sin comprometer la recarga o el funcionamiento, se implementó una modificación improvisada en el circuito aprovechando un interruptor mecánico disponible en la caja física:
    1. Se cortó la pista de cobre en un punto clave del camino de la señal de alimentación de la batería (`V_batt`).
    2. Se realizó una segunda perforación con taladro en una zona libre de pistas y componentes del PCB.
    3. Se soldaron hilos de conexión desde los extremos de la pista cortada, pasando estos cables a través del nuevo orificio taladrado hacia la parte exterior/posterior de la placa.
    4. Se conectaron los hilos al interruptor integrado de la caja, de modo que al abrir el interruptor se desconecta físicamente la batería del resto del circuito de alimentación de la placa, permitiendo apagar el dispositivo completamente.

*   **Impacto para futuras revisiones de hardware:**
    *   Integrar un interruptor deslizante de encendido/apagado (*slide switch*) o un circuito de control de encendido mediante pulsador (*soft latching power switch*) en el diseño esquemático y del PCB.
    *   Diseñar rutas y pads dedicados para cablear cómodamente un interruptor externo si se prefiere mantener en la caja, evitando tener que realizar cortes de pista manuales y taladrados improvisados en producción.

---

<a id="sec-2-3"></a>
### **[2.3 Sobrecalentamiento de U14 (TP4056X) y Parada del Sistema](#sec-2-3)**

*   **Descripción del problema:**
    Tras dejar la tarjeta completamente montada en su caja en funcionamiento durante aproximadamente 10 minutos, el sistema dejó de operar por completo. 
    
    Durante las tareas de verificación, se detectó lo siguiente:
    *   El circuito integrado de carga de batería **U14** (`TP4056X-42-ESOP8`) se encontraba sumamente caliente al tacto.
    *   La tensión en la línea de la batería (`V_batt`) indicaba un valor de **0V**.
    *   Esto sugiere que el chip de protección o de carga ha entrado en fallo permanente, o bien se ha activado algún mecanismo interno de protección térmica que desconecta la salida para evitar daños catastróficos.
