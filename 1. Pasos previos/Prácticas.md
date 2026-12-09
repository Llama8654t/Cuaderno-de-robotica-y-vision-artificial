# Encendido de ledes alternativo💡🔁💡
En esta práctica montamos un circuito básico en el que conectamos a la placa base, a una fuente de energía, y al mismo tiempo a una placa de prototipado. Esta placa de prototipado tiene conectadas dos resistencias de 220 ohms y dos ledes de colores (preferiblemente de distintos colores).
![](Imágenes/uno.png)
Imágen del circuito

El objetivo de esta práctica es conseguir que estos dos ledes parpadeen alternativamente, es decir, uno se enciende, se apaga, se enciende el otro, se apaga el otro, se enciende este... Así en bucle, la forma en la que se consigue esto es programando la placa de arduino.
Yo he usado este código

![](Imágenes/Captura.PNG)

Imágen del código

### int:
Crea una variable que solo registra números enteros
### pinMode:
Determina si un pin recibe datos/electricidad (INPUT) o si los manda (OUTPUT)
### setup:
código que solo se hace una vez
### loop:
código que se repite
### digitalWrite:
determina si un pin digital esta activado o no.
### delay:
determina cuantos milisegundos debe de esperar el código antes de continuar.

# Pulsador🛎️
En esta práctica tenemos un diodo led apagado, una resistencia y un pulsador (la placa arduino y de prototipado se asumen de aquí en adelante).
![](Imágenes/Digit.png)
Imágen del circuito

Esta práctica radica en que cuando pulses el botón el led parpadee y cuando no, se quede apagado.
Para conseguir este propósito debes conectar el circuito de la forma indicada arriba y programar este código.

![](Imágenes/ideal.png)

Imágen del código

Al hacer esto el led no recibirá energía excepto mientras este el botón pulsado lo que hará que la reciba a intervalos y que parpadee.

# Potenciómetro motor serie🎛️🖥️
En esta práctica debemos hacer aparecer distintos valores del 0 al 1023 en el monitor serie según un potenciómetro usando este código

![](Imágenes/duh.png)

[![](https://img.youtube.com/vi/V4t4Z5Ap5OQ/0.jpg)](https://www.youtube.com/watch?v=V4t4Z5Ap5OQ)

### float:
Crea una variante que puede registrar decimales
### Serial.begin:
Crea el monitor serial
### analogRead():
Detecta el valor que hay en un pin analógico determinado
### Serial.println:
Escribe en el monitor serial algo y baja a la línea de abajo.

# Mapeado de datos del potenciómetro🗺️🎛️
En esta práctica el objetivo es traducir los valores de 0/1023 a 0/100 con la función de mapeado.

![](Imágenes/Soleil.png)

[![](https://img.youtube.com/vi/5j6acxE6GcQ/0.jpg)](https://www.youtube.com/watch?v=5j6acxE6GcQ)

### map():
Convierte un espectro de valores en otro de forma proporcional.


# PMW💡🎛️
Para esta práctica hay que hacer lo mismo que en la anterior pero usando el analogWrite para que según el valor el led brille más o menos

![](Imágenes/Gesellschaft.png)

[![](https://img.youtube.com/vi/TpQccybsYxI/0.jpg)](https://www.youtube.com/watch?v=TpQccybsYxI)

### analogWrite():
Según el valor que escribamos el led se apagara y se encenderá durante intervalos más largos provocando que de la impresión de que brilla menos o más.

# Ultrasonidos🔊📡
Para esta práctica tenía que conseguir hacer programa en el que cuando un objeto estaba a menos de 15cm de un ultrasonido un diodo LED se encendía. Para este reto deberé de usar las librerías del ultrasonidos

![](Imágenes/Ungefeizer.PNG)

[![](https://img.youtube.com/vi/xI_w7dAS9mk/0.jpg)](https://www.youtube.com/watch?v=xI_w7dAS9mk)

### #include:
Usa una librería instalada en el ordenador
### #define:
Crea una variable que acepta todo tipo de valores.
### Ultrasonic x():
Crea un objeto de acuerdo con la librería el cual tiene asignados un trigger y un echo


# Control de luminosidad de ledes según distancia📡🔊💡📈
Aquí necesitó crear un código parecido al anterior pero el led debe de iluminarse progresivamente según se acerca al ultrasonidos.

![](Imágenes/walpurgisnatch.PNG)

[![](https://img.youtube.com/vi/8RFkgRrufio/0.jpg)](https://www.youtube.com/watch?v=8RFkgRrufio)

# Control de límite de detección para encendido de led🎛️📡📈💡
Esta práctica es como la primera práctica de ultrasonidos pero un potenciómetro cambia la distancia a la que el led se enciende

![](Imágenes/saizendaisekai.PNG)

[![](https://img.youtube.com/vi/fxPZXGG_YLo/0.jpg)](https://www.youtube.com/watch?v=fxPZXGG_YLo)

# Servomotor⚙️
En esta práctica se debe cambiar las posiciones y aprender a usar un servomotor.

![](Imágenes/schemacraft.png)

![](Imágenes/zwei.PNG)
