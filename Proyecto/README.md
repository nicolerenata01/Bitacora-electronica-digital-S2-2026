#### Descripción formal de lo que quieren hacer:   
El proyecto es una abstracción de sistemas complejos del agua, natural como lo es una cuenca hidrográfica y uno de infraestructura, una la red de distribución, trabajando su unidad mínima, la gota. Para esto contruyo un dispositivo de dos recipientes, uno arriba que actúa por gravedad como una torre de agua rural, desde el cual el agua cae de manera intermitente sobre una superficie receptora. Cada gota es captada por dos sensores, uno que detecta la vibración del impacto, y uno que detecta la presencia del agua. Las señales captadas por los sensores dibujan una ramificación que va creciendo en cada goteo y termina formando una red de afluentes, similar a las cuencas.    
A través de un Arduino que recibe ambas señales desde el sensor de agua y un piezoeléctrico, pasada por procesos donde se amplifican sus señales para que los datos sean mas precisos, y envía estos datos a P5.js. Allí, cada gota libera partículas que se desplazan con movimiento browniano hasta tocar el río ya formado.   
La representación visual toma como referencia el ejemplo de Processing Brownian motion (desplazamiento aleatorio e irregular de partículas microscópicas suspendidas en un fluido, líquido o gas, debido a los choques constantes con las moléculas del medio). En este caso, el movimiento de las partículas no es independiente, sino que se activa y se calcula a partir de los datos que entregan los sensores en cada gota.
![img](Brow.png)    
Sensores:    
- Sensor piezoeléctrico: disco que genera un pequeño voltaje cuando recibe presión o vibración. Se conecta a la entrada analógica A0 del Arduino, con una resistencia de 1 MΩ entre A0 y GND que descarga la señal y evita lecturas falsas. Va pegado bajo la superficie donde caen las gotas, de modo que cada impacto produce un pico de señal. El Arduino mide la diferencia entre el valor máximo y el mínimo en ventanas de 20 ms, aprende el nivel de ruido en reposo al encenderse y considera como gota solo los golpes que sobresalen por encima de ese ruido. La fuerza del golpe se traduce en la intensidad de la gota.
- Sensor de agua ESP32 (módulo de pines + − S): placa con pistas metálicas intercaladas que conducen la electricidad cuando el agua las toca; mientras más agua hay sobre la placa, mayor es el voltaje en su salida analógica (S). Se conecta a 5V, GND y a la entrada A1. Se ubica inclinado donde caen las gotas, para que el agua escurra. El Arduino compara cada lectura con el nivel promedio reciente y detecta una gota cuando el valor sube de golpe; si la placa queda mojada, el promedio se adapta y puede seguir detectando las gotas siguientes.

#### Conceptualización (1 párrafo):   
El ejercicio parte de una pregunta que está presente en mi proyecto de egreso, ¿cómo percibimos la naturaleza como sociedad? En el caso del agua, existen distintos sistemas que la organizan, las cuencas formadas por afluentes, las redesde distribución, etc. Generalmente los conocemos a través de mapas, datos y modelos que simplifican su complejidad y la traducen en información que permite administrarla y aprovecharla con fines económicos.
Este ejercicio plantea eso desde una escala mínima, una gota cae, en ese pequeño gesto y cotidiano, se encuentra presente todo un sistema, el agua almacenada, distribuida y que, al caer, vuelve a ser registrada. 
La imagen que resulta nunca es el agua misma, sino una huella de lo que ocurrió. Algo parecido pasa en la naturaleza misma, los rios como se forman, nos permiten reconocer y conocer un territorio y sus características físicas. De alguna manera, esto se relaciona con nuestra forma de conocer la naturaleza.   
En este caso tomo la distribución de agua potable rural, ya que sus torres es algo habitual para quienes vivimos en esas zonas, como puede estar tan limitado el uso de este elemento del que dependemos, cuyo acceso y disponibilidad están condicionados por una infraestructura y una gestión determinadas..
![img](Torre_agua.jpg)   
 
#### Diagrama de flujo (con sensores y actuadores):       
**Recipiente superior con agua**   
   ↓   
**Goteo por gravedad**   
   ↓
**La gota impacta sobre un recipiente**   
   ↓   
**Se produce una variación sonora**   
   ↓    
**El micrófono MAX4466 (sensor) capta el sonido**    
   ↓    
**Arduino recibe la señal analógica**    
   ↓    
**Procesamiento de la señal**    
   ↓    
**Detección de un posible impacto**
   - Si no se detecta: continúa leyendo la señal.
   - Si se detecta: calcula la intensidad sonora.
   ↓    
**Envío de datos mediante comunicación serial**    
   ↓    
**Processing recibe los datos**    
    ↓    
**Cada impacto agrega un fragmento al dibujo**   
    ↓     
**La intensidad sonora modifica la curvatura**    
    ↓    
**El tiempo entre gotas modifica la continuidad**    
    ↓    
**Construcción progresiva de una línea que representa un río**    

#### Dibujo esquemático (cómo va conectado al Arduino):
![img](piezo.png)   
Piezoeléctroco
![img](sensor_agua.png)    
Sensor agua ESP32

#### Boceto de instalación. Ojalá tenga escala, referencias, sitio en la sala, sensores y actuadores: 
![img](Boceto.jpeg)    
**Medidas**   
1m x 1m x 1m   
Uso de piso, si proyecto el río en vivo, necesito una pantalla o muro.

#### Cod
