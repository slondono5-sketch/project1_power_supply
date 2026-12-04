# Manual de usuario · Fuente de alimentación multisalida

**Ingeniería Mecatrónica · UTP | Proyecto 1 de Prototipado Electrónico | PCB V1R0**

La fuente permite alimentar circuitos de laboratorio con cuatro tensiones fijas y una ajustable. Todas las salidas comparten el retorno **GND**. Este manual identifica las borneras de la revisión V1R0 y describe cómo usar un equipo ensamblado, cerrado y comprobado por el responsable del laboratorio.

> **Antes del primer encendido.** La revisión analizada requiere una corrección. En el diseño, R100 está conectada entre el bus rectificado y GND. Su valor es 1 kΩ y su potencia nominal es 0,05 W. A los 24 V nominales disiparía 0,58 W; a los 30 V previstos sin carga, 0,90 W. Mantén la placa fuera de servicio hasta que el responsable corrija esta etapa, compruebe la descarga del banco de condensadores y valide en banco el equipo, sus protecciones y las corrientes admisibles. Los pasos de uso que siguen corresponden al equipo ya habilitado.

## 1. Identifica la salida

Busca la referencia en la placa o su etiqueta equivalente en el panel del equipo. En las **cinco borneras de salida**, el pin **1** es GND y el pin **2** entrega la tensión de la tabla. Identifica el número del pin por el marcado del equipo. La orientación izquierda/derecha cambia al girar la placa.

| Si tu circuito necesita… | Bornera de la PCB | Pin 2 medido respecto al pin 1 | Corriente objetivo de diseño | Fusible en el esquema |
|---|---|---:|---:|---|
| Alimentación de 12 V | J1 | +12 V | 5 A | F1 |
| Alimentación de 5 V | **`1`** (junto al circuito de F2) | +5 V | 5 A | F2 |
| Lógica de 3,3 V | J2 | +3,3 V | 3 A | F3 |
| Una tensión positiva ajustable | J3 | +1,25 a +15 V previstos | 3 A | F4 |
| Una alimentación negativa | J4 | −12 V | 1 A | F5 |

La referencia de la bornera de 5 V es literalmente **`1`**. **J1 entrega +12 V**. Verifica con un multímetro el voltaje antes de conectar un circuito de 5 V. Usa únicamente las corrientes verificadas para el equipo físico por el laboratorio. En particular, el proyecto deja pendiente demostrar 1 A en la salida negativa.

## 2. Qué ocurre al encender

El diseño utiliza un transformador externo de 120 V CA a 18 V CA. El secundario llega a J102, donde el puente D100 rectifica ambos semiciclos. Los seis condensadores C100–C105 almacenan energía y suavizan la tensión para formar un bus común de unos 24 V CC nominales. El LED D102 indica presencia de tensión en esa etapa. Al apagar, los condensadores pueden conservar carga incluso después de que el LED se apague.

Desde el bus, U200, U300 y U400 reducen la tensión para producir +12 V, +5 V y +3,3 V. U500 alimenta la salida ajustable. El potenciómetro VR500 modifica la señal de realimentación con la que ese regulador fija la tensión de J3. La quinta rama utiliza un convertidor inversor para obtener −12 V respecto al mismo GND. Cada salida pasa por su propio fusible. Un fallo en la etapa de entrada puede afectar a las cinco.

**Zona de usuario:** interruptor exterior, salidas de baja tensión y mando de ajuste accesible desde el exterior. El circuito de entrada incluye tensión de red. Deja el cableado del transformador, los fusibles y las mediciones internas al responsable del laboratorio. Si la placa está expuesta o el mando solo se alcanza acercándose a conductores de red, solicita el montaje adecuado antes de usarla.

## 3. Conecta y comprueba una carga

1. Con la fuente apagada y la carga desconectada, consulta la tensión, polaridad y consumo de tu circuito. Elige la bornera correspondiente. Si vas a utilizar varias salidas, respeta los límites individuales y simultáneos validados para ese equipo.
2. Prepara el multímetro. Conecta la punta negra a **COM**, la roja a **V/Ω** y selecciona **V⎓** (tensión continua). Coloca la negra en el pin 1 y la roja en el pin 2 de la salida elegida. La medida se hace en paralelo. Usar la entrada de amperios de esta forma puede cortocircuitar la salida.
3. Enciende sin carga y lee la tensión. En J4, con las puntas en ese orden, la pantalla debe mostrar aproximadamente **−12 V**. Para una salida fija, el objetivo del proyecto es ±3 %. Si la lectura tiene otro signo o está fuera del intervalo permitido por tu carga, apaga y revisa la identificación antes de continuar.
4. Apaga y espera a que el multímetro indique aproximadamente 0 V en la salida. Conecta GND de la carga al pin 1 y su entrada de alimentación al pin 2. En J4, esa entrada de la carga debe estar identificada como alimentación **negativa**.
5. Enciende y vuelve a medir en los bornes de la carga. Si la tensión cae o fluctúa, apaga y desconecta la carga antes de revisar el cableado. Mantén libres las aberturas de ventilación.
6. Al terminar, apaga el equipo y comprueba que la tensión de salida haya caído antes de retirar los cables. Esta comprobación exterior no autoriza a abrir el gabinete.

### Ejemplo: ajustar J3 a 9 V

Con la carga desconectada, mide entre J3-1 (negra) y J3-2 (roja). Enciende la fuente y mueve lentamente el mando de VR500 mientras observas la lectura. Si la tensión se aleja de 9 V, gira en sentido contrario. Cuando se estabilice en **9,0 V**, apaga, espera la descarga de la salida y conecta la carga. Al encender de nuevo, confirma que sigue recibiendo 9 V. VR500 ajusta la **tensión**; el diseño no documenta un mando de límite de corriente para el usuario.

### Ejemplo: alimentar un circuito de ±12 V

Con la fuente apagada y las salidas descargadas, conecta el terminal **+V** del circuito a J1-2, su **0 V** a J1-1 y su terminal **−V** a J4-2. J1-1 y J4-1 comparten GND. Antes de conectar el circuito, comprueba por separado +12 V y −12 V respecto a ese retorno. Entre J1-2 y J4-2 hay aproximadamente **24 V**. Evita unir entre sí los pines 2 o combinar salidas en serie para aumentar la tensión.

## 4. Si algo no funciona

| Lo que observas | Qué hacer |
|---|---|
| Ninguna salida entrega tensión | Apaga, desconecta las cargas y revisa el cable y el interruptor exteriores. Si persiste, entrega el equipo al responsable para revisar la entrada común. |
| Una sola salida marca 0 V | Confirma la bornera y repite la medida sin carga. Si las demás funcionan, informa qué salida falló y qué carga tenía conectada. Su fusible está identificado en la tabla. Nunca lo puentees. |
| Esperabas 5 V y aparecen 12 V | Apaga antes de conectar la carga. Comprueba si mediste en J1. La salida de 5 V está en la bornera marcada `1`. |
| La tensión ajustable cambia de forma inesperada | Desconecta la carga y verifica J3 con el multímetro. Si VR500 no permite obtener una lectura estable, retira el equipo de servicio. |
| Hay olor a quemado, humo o calentamiento anormal | Corta la alimentación desde un punto seguro y avisa al responsable. Deja el equipo fuera de servicio hasta que se identifique la causa. |

## Archivos de referencia

La identificación de bornes sigue el [esquemático jerárquico de Altium](../PCB/Trunk/000_HIERARCHICAL.SchDoc) y el [archivo de PCB V1R0](../PCB/Trunk/Main_PCB_V1R0_XXXXXX.PcbDoc) de la revisión `fbcdaad`. El PDF del proyecto conserva una numeración anterior. Para revisar el dimensionamiento, consulta la [etapa de entrada](../PCB/Trunk/100_AC_DC.SchDoc), las [especificaciones](01_Especificaciones.md) y el [árbol de potencia](06_Arbol_de_Potencia.md).
