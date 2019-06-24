# Funcionamiento:

# Circuito de adquisición:

Nuestro Acompañante médico – 01 tiene como primera etapa de funcionamiento un circuito de adquisición. Este, es básicamente el mismo circuito de adquisición que se empleó en el primer proyecto para el osciloscopio digital. De hecho, para poder comprobar el funcionamiento de los sensores, y saber cómo se podía enviar la data a la computadora, conectamos los sensores a los canales analógico y digitales de nuestro osciloscopio digital. Aunque el sistema de adquisición fue prácticamente el mismo, tuvimos que hacer algunas modificaciones:

1-	El acelerómetro funciona con un voltaje de alimentación de 3V, por lo cual debimos colocar un circuito regulador de 3V para poder alimentarlo. Este regulador fue implementado utilizando un LM317T.

![](https://github.com/EsauGil/Proyecto-2/blob/master/regulador-lm317t.jpg)

Diagrama de pines del LM317

Imagen fuente: electronicoscaldas.com

A continuación, una imagen del circuito de adquisición completo: 

![](https://github.com/EsauGil/Proyecto-2/blob/master/Circuito%20de%20adquisici%C3%B3n.jpg)

Circuito regulador de 3V, esquemático:

Colocar imagen de la simulación del circuito de 3V.
2-	Otra de las modificaciones que debimos realizar, en el caso del acelerómetro fue colocarle un filtro pasa bajos, puesto que era necesario para mejorar la calidad de la data que estábamos adquiriendo a través del sensor. La relación empleada para ello fue 1/2πRC = F, el valor de R suministrado fue 8,5KΩ y C =100nf.

## Sensores utilizados:

## Digitales:

•	Switch on – off

Como ya mencionamos, uno de los sensores digitales utilizados fue un Switch on – off, el mismo tiene tres patas, de las cuales una es referencia, otra es normalmente cerrado, y la otra es normalmente abierto. La referencia la colocamos a tierra, puesto que el chip de entrada del canal digital del osciloscopio es un inversor, y la pata de normalmente abierto está conectada a la entrada del canal digital del osciloscopio. 

![](https://github.com/EsauGil/Proyecto-2/blob/master/switch1.jpg)

Switch vista 1

![](https://github.com/EsauGil/Proyecto-2/blob/master/switch2.jpg)

Switch vista 2

•	SRF04 - Ultra-Sonic Ranger by Devantech

![](https://github.com/EsauGil/Proyecto-2/blob/master/Ultrasonido.JPG)

Tarjeta del ultrasonido

Este ultrasonido nos permite detectar la presencia de un objeto y la distancia a la que el mismo esta del ultrasonido. Para ello emplea un sonar, envía una señal y luego la recibe, y de acuerdo al tamaño de la distancia a la que está el objeto frente al sensor es el ancho del pulso que emite el sensor. Como Trigger debe colocársele una señal, que en nuestro caso era una señal de baja frecuencia. 

![](https://github.com/EsauGil/Proyecto-2/blob/master/Diagrama%20de%20las%20conexiones%20del%20ultrasonido.JPG)

Diagrama de conexiones del ultrasonido

Entre sus características tenemos:

•	El valor del voltaje de alimentación es de +5V
•	El máximo rango que puede manejar es de 10,7 metros
•	El rango mínimo es de 26 Cms

![](https://github.com/EsauGil/Proyecto-2/blob/master/Ultrasonido1.jpg)

Ultrasonido, vista frontal

![](https://github.com/EsauGil/Proyecto-2/blob/master/Ultrasonido2.jpg)

Ultrasonido, vista posterior

## Analógicos.

## Acelerómetro MMA7260Q: XYZ

El sensor analógico que utilizamos fue el acelerómetro MMA7260Q: XYZ, el cual funciona con los tres ejes, X, Y, Z. En nuestro caso, sólo tomamos el eje Z, puesto que queríamos medir cuando un paciente sufriera una caída. Para ello, observamos los picos hacía abajo que nos arrojara la señal y, a partir de un valor determinado, lo tomamos como el umbral que iba a determinar si la caída se produjo o no. 

![](https://github.com/EsauGil/Proyecto-2/blob/master/MMA7260Q_%20XYZ%20Pin%20Connections.JPG)

Diagrama de pines del MMA7260Q: XYZ.

Nuestro chip estaba conectado en una tarjeta de prueba AN3109. 

![](https://github.com/EsauGil/Proyecto-2/blob/master/Tarjeta%20de%20evaluaci%C3%B3n%20del%20acelerometro.JPG)

Tarjeta de evaluación para el acelerómetro

El chip que estaba conectado era el MMA7260Q, sin embargo, la conexión es exactamente la misma que la de la imagen superior:

![](https://github.com/EsauGil/Proyecto-2/blob/master/Aceler%C3%B3metro1.jpg)

Acelerómetro, vista frontal

![](https://github.com/EsauGil/Proyecto-2/blob/master/Aceler%C3%B3metro2.jpg)

Acelerómetro, vista posterior


Entre las características de nuestro acelerómetro tenemos:

•	VDD: Voltaje empleado para la alimentación (3V)
•	VSS: Tierra
•	X, Y, Z: Salidas de los ejes, en nuestro caso solo usamos el eje Z.
•	Ancho de banda del eje Z: 150Hz

La frecuencia de muestreo a la que estaba operando el DEMOQE128 era de 2Khz, fue precisamente este factor lo que nos hizo saber que era necesario agregarle un filtro adicional en el sistema de adquisición al canal analógico por donde estábamos capturando la señal de nuestro sensor, con la finalidad de adquirir la data de la manera más precisa posible. Como ya mencionamos, los valores de R y C para el filtro fueron R = 8,5KΩ y C = 100nf.
Para mayor detalle sobre las pruebas del circuito de adquisición, puede visualizarse el primer informe, puesto que es básicamente el mismo circuito.

# Programación del DEMOQE128:

Las salidas del circuito de adquisición van conectadas a las entradas del DEMOQE128 para ser procesadas. La señal correspondiente al canal analógico luego de ser tomada, pasa a través del conversor analógico digital para ser enviadas a través del puerto serial mediante un protocolo de comunicación a la computadora, para luego ser procesada la data por la aplicación hecha en Processing. Sin embargo, entre las condiciones de diseño se pedía la implementación de un filtro digital en el DEMOQE128. La opción elegida por nosotros fue un filtro FIR de orden 16, y el mismo se activa o desactiva pulsando un botón en el DEMOQE128, así que, si el filtro esta implementado, la señal pasa del ADC al filtro y luego de allí al empaquetado y luego es transmitida por el puerto serial.

Insertar main.c
Event.c

Sobre la tarjeta DEMOQE128, ya se explicaron sus caracteristicas en el informe anterior, por ello continuamos con el protocolo de comunicación.

## Protocolo de comunicación:

Nuestro protocolo de comunicación cuenta con las siguientes características:

•	3 bytes de data
•	2 Khz de velocidad
•	48.000 baudios

![](https://github.com/EsauGil/Proyecto-2/blob/master/Protocolo%20de%20comunicaci%C3%B3n.JPG)

Imagen explicativa del protocolo de comunicación adoptado

Descripción:

•	1: bit de cabecera, usado para designar el inicio de la cadena.
•	0: bit indicativo de que dicho byte no es el primero de la cadena.
•	Ln: bit libre, hay 3 en nuestro protocolo.
•	D1: bit del primer canal digital.
•	D2: bit del segundo canal digital.
•	An: bits que conforman el canal analógico, el cual es de 16 bits. Los bits más significativos son los que tienen menor subíndice, n=1, 2, 3…, 16.


