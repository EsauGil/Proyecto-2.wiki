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

![](https://github.com/EsauGil/Proyecto-2/blob/master/Circuito%20esquematico%20de%20la%20fuente%20de%203V.JPG)

A continuación, la imagen de los resultados obtenidos en la simulación, donde se constata que efectivamente el voltaje obtenido es de 3V:

![](https://github.com/EsauGil/Proyecto-2/blob/master/Simulaci%C3%B3n%20Fuente%20de%203V.JPG)

En este enlace puede consultar el archivo de [simulación](https://github.com/EsauGil/Proyecto-2/blob/master/Simulacion%20Fuente%20de%203V%20Multisim%2012.ms12) de Multisim 12.

2-	Otra de las modificaciones que debimos realizar, en el caso del acelerómetro fue colocarle un filtro pasa bajos, puesto que era necesario para mejorar la calidad de la data que estábamos adquiriendo a través del sensor. La relación empleada para ello fue 1/2πRC = F, el valor de R suministrado fue 8,5KΩ y C =100nf.

## Sensores utilizados:

## Digitales:

•	### Switch on – off

Como ya mencionamos, uno de los sensores digitales utilizados fue un Switch on – off, el mismo tiene tres patas, de las cuales una es referencia, otra es normalmente cerrado, y la otra es normalmente abierto. La referencia la colocamos a tierra, puesto que el chip de entrada del canal digital del osciloscopio es un inversor, y la pata de normalmente abierto está conectada a la entrada del canal digital del osciloscopio. 

![](https://github.com/EsauGil/Proyecto-2/blob/master/switch1.jpg)

Switch vista 1

![](https://github.com/EsauGil/Proyecto-2/blob/master/switch2.jpg)

Switch vista 2

•	### SRF05 - Ultra-Sonic Ranger by Devantech

![](https://github.com/EsauGil/Proyecto-2/blob/master/Ultrasonido.JPG)

Tarjeta del ultrasonido

Este ultrasonido nos permite detectar la presencia de un objeto y la distancia a la que el mismo esta del ultrasonido. Para ello emplea un sonar, envía una señal y luego la recibe, y de acuerdo al tamaño de la distancia a la que está el objeto frente al sensor es el ancho del pulso que emite el sensor. Como Trigger debe colocársele una señal, que en nuestro caso era una señal de baja frecuencia. 

![](https://github.com/EsauGil/Proyecto-2/blob/master/Diagrama%20de%20las%20conexiones%20del%20ultrasonido%20SRF05.jpg)

Diagrama de conexiones del ultrasonido

Entre sus características tenemos:

•	El valor del voltaje de alimentación es de +5V

•	El máximo rango que puede manejar es de 4 metros

•	El rango mínimo es de 1,7 cms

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

A continuación, los códigos empleados para programar nuestro DEMOQE128:

1. [main.c](https://github.com/EsauGil/Proyecto-2/blob/master/main.c)

2. [Events.c](https://github.com/EsauGil/Proyecto-2/blob/master/Events.c)

Sobre la tarjeta DEMOQE128, ya se explicaron sus características en el [informe anterior](https://github.com/EsauGil/Proyecto-1/wiki/Osciloscopio-Digital-Esa%C3%BA-Gil-y-Romer-Mena), por ello continuamos con el protocolo de comunicación.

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

## Interfaz gráfica: Aplicación hecha con Processing.

Una vez hemos enviado la información correspondiente a los 3 sensores desde el DEMOQE128, esta es recibida a través del puerto serial de la computadora.

Nuestra aplicación, realizada con Processing, recibe la información enviada a través del puerto serial desde el DEMOQE128, el cual envía un byte a la vez, y para ello verifica que efectivamente el paquete que se vaya a mandar, se haya enviado y que quede el puerto serial libre para poder hacer el próximo envío de paquetes.

Una vez comienza a recibir datos la aplicación, a través del puerto serial, verifica que el primer bit del byte recibido sea un uno, es decir, que el número recibido sea mayor que 127 en formato binario, debe ser mayor que 10000000, cuando esa condición se cumple, se comienza a recibir la trama de datos y se colocan en orden los 3 bytes recibidos.

Tras la recepción de datos, se realizan una serie de operaciones lógicas: shifts (<< o >>), and (&) y or (|) y de operaciones matemáticas de multiplicación o división por una constante para escalar de manera correcta la data adquirida, que permiten separar y agrupar el conjunto de datos correspondientes a cada canal, lo que se corresponde con el desentramado. 

Este desentramado nos permite obtener la data del sensor analógico, la cual está formada por 16bits, y la de los dos sensores digitales, que vienen cada uno en un bit.

Toda esta data recibida va a ser operada para poder mostrar la información al usuario del Acompañante médico – 01.
A continuación, una foto de la interfaz:
 
![](https://github.com/EsauGil/Proyecto-2/blob/master/interfaz_projecto_2.JPG)
 
Interfaz gráfica del Acompañante médico – 01

La interfaz mide 500*600 pixeles y consta de:

1.	Pantalla de 500*200 pixeles, la cual va a graficar la señal recibida del acelerómetro, para indicar el movimiento del paciente y si ha sufrido o no una caída.

2.	Mensaje 1: Luces Habitación: On – Off. Indica si las luces de la habitación del paciente están encendidas o no, esto se simula a través del switch digital. 

3.	Mensaje 2: Paciente sufrió caída: Si – No. Las caídas se simulan con el acelerómetro, para ello, se estableció un número de comparación, donde, si la variable caída es menor a 63, entonces indica que la caída se ha producido, en caso contrario marca no. El número 63 se obtuvo tras realizar una serie de pruebas en el laboratorio, simulando las caídas que podría sufrir un paciente, y se llegó a la conclusión de que ese era un valor que cumplía con los requerimientos. Entre las pruebas realizadas tenemos, subir y bajar escaleras, simuladas con una silla. Brincos, agacharse, caminar, etc. 

En este punto es importante destacar que se tomó en cuenta la necesidad de emitir una alarma sonora cuando el paciente sufriera una caída, de hecho, estas líneas de código existen y están comentadas en el código de la aplicación puesto que Processing tiene un retardo cuando reproduce las canciones y, sumado a la cantidad de información que maneja la aplicación, esta se puso sumamente lenta y por ello se decidió no implementar esta alarma.

Otro punto a destacar es que, en los detectores de caídas disponibles en el mercado, se utilizan varios sensores para determinar si la caída efectivamente se produjo, no uno como utilizamos nosotros, que fue el acelerómetro, del cual tomamos la señal del eje Z para tomar solo la variación de la altura, la cual se observa en el osciloscopio como un pico negativo.

4.	Mensaje 3: Habitación ocupada: Si – No. Esto lo simulamos a través del ultrasonido. Para ello, establecimos una distancia de referencia, en la cual el ancho del pulso sería de 24 pixeles, lo cual representaba 2,07 metros aproximadamente. La fórmula para el cálculo de la distancia es: 

X = ancho del pulso*500/5800

Un pulso de ancho 24, da 2,07 m como ya mencionamos.

Teniendo este valor como referencia, al captar un pulso de menor ancho, nuestro programa indica que hay presencia en la habitación.

Para los casos de los sensores digitales, los cuales envían señales que son uno (1) o cero (0), debimos activar banderas para poder medir, en el caso del ultrasonido, el ancho del pulso, y en el caso del switch, si este había sido pulsado o no, y para saber en qué condición se estaba, si en uno o en cero, lo que nos indicaría que mensaje se iba a mostrar en la pantalla de la interfaz.
 
El tamaño del arreglo que se va a llenar para ser graficado es de 500, que se corresponde con el largo de la pantalla. De hecho, el proceso de adquisición de data y de desempaquetado se realiza unas 500 veces y al llegar a este número, una variable usada como flag se activa y se detiene la recepción de data para imprimir los arreglos de data obtenidos si alguno de estos canales se encuentra activado, luego de eso, se reinicia el contador de los arreglos a 0 y se habilita la recepción de data a través del puerto serial, se limpia el buffer y se repite el proceso.

Aquí una imagen de la interfaz en funcionamiento:

![](https://github.com/EsauGil/Proyecto-2/blob/master/Interfaz%20gr%C3%A1fica.jpg)

Aquí le agregamos un botón de reset (el rojo) para poder desactivar la alerta de caída del paciente, lo que indica que ya alguien está al tanto de la caída del paciente y ha ido a socorrerlo.

A continuación, los enlaces al código hecho en Processing y a la carpeta data, que contiene los tipos de letras implementados en el código y la melodía empleada para la alarma.

•	[Proyecto_2](https://github.com/EsauGil/Proyecto-2/blob/master/Proyecto_2.pde)

•	[data](https://github.com/EsauGil/Proyecto-2/blob/master/data.zip)


