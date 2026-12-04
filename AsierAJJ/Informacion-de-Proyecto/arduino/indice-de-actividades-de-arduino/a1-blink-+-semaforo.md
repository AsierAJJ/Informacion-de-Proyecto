# A1 – Blink + Semáforo

## Módulo Profesional Optativo 000 – Bloque 2: Arduino

## Actividad 1 – Blink, LED y Semáforo

**Ciclo Formativo:** Grado Medio en SMX\
**Nombre del alumno:** Asier Gutierrez Jimenez

***

## 1. Capítulo 0 – Blink

### 1.1. Objetivo

El objetivo de esta práctica es aprender a controlar el parpadeo del LED azul integrado en la placa ESP32-S3 WROOM utilizando Arduino IDE.

Para realizarlo, conectaremos la placa al ordenador mediante un cable USB y cargaremos un programa que enciende y apaga el LED cada segundo.

### 1.2. Componentes necesarios

* Placa ESP32-S3 WROOM.
* Cable USB.

### 1.3. Preparación y configuración

Para comenzar, conectamos la placa ESP32-S3 WROOM al ordenador mediante el cable USB.

Después, abrimos Arduino IDE y seleccionamos la configuración indicada en la actividad:

{% stepper %}
{% step %}
### Entramos en el menú **Tools**.
{% endstep %}

{% step %}
### Seleccionamos **Upload Mode**.
{% endstep %}

{% step %}
### Elegimos **USB-OTG CDC (TinyUSB)**.
{% endstep %}

{% step %}
### Seleccionamos el puerto serie correspondiente a nuestra placa.
{% endstep %}

{% step %}
### Pulsamos el botón **Upload** para compilar y cargar el programa.
{% endstep %}
{% endstepper %}

El número del puerto puede cambiar dependiendo del ordenador utilizado.

### 1.4. Información sobre el LED azul

El LED azul integrado en la placa ESP32-S3 WROOM está conectado al pin GPIO2 (IO2).

Cuando cargamos el programa Blink, el LED comienza a encenderse y apagarse de forma repetida.

Este parpadeo indica que la placa ha sido configurada correctamente y está ejecutando el programa.

### 1.5. ¿Qué son `void setup()` y `void loop()`?

Son las dos funciones principales que normalmente encontramos en un programa de Arduino.

**`void setup()`**

Es la función que se ejecuta una sola vez cuando encendemos o reiniciamos la placa. Se utiliza principalmente para configurar los componentes y los pines que vamos a utilizar.

En esta práctica configuramos el GPIO2 como una salida para poder controlar el LED.

**`void loop()`**

Es la función que se ejecuta continuamente mientras la placa está encendida. Cuando termina de ejecutar todas sus instrucciones, vuelve automáticamente al principio.

En esta práctica se utiliza para encender y apagar el LED repetidamente.

### 1.6. ¿Qué quiere decir la línea `#define LED_BUILTIN 2`?

Esta línea define una constante llamada `LED_BUILTIN` y le asigna el valor 2.

Esto significa que cada vez que utilizamos `LED_BUILTIN` en el programa, Arduino lo interpreta como el número del pin GPIO2.

Se utiliza para identificar de forma más sencilla el pin al que está conectado el LED integrado.

### 1.7. ¿Qué quiere decir la línea `delay(1000);`?

La función `delay()` sirve para detener temporalmente la ejecución del programa.

El número que aparece entre paréntesis indica el tiempo de espera en milisegundos.

En este caso, `delay(1000);` significa que el programa espera 1000 milisegundos, es decir, 1 segundo, antes de continuar ejecutando la siguiente instrucción.

### 1.8. Código utilizado

```cpp
#define LED_BUILTIN 2

// Se ejecuta una sola vez al iniciar la placa
void setup() {
    // Configuramos el pin del LED como salida
    pinMode(LED_BUILTIN, OUTPUT);
}

// Se ejecuta continuamente
void loop() {
    // Encendemos el LED
    digitalWrite(LED_BUILTIN, HIGH);
    delay(1000);

    // Apagamos el LED
    digitalWrite(LED_BUILTIN, LOW);
    delay(1000);
}
```

### 1.9. Información de las funciones del programa

Las funciones utilizadas en el programa se pueden consultar en la documentación oficial de Arduino.

**`pinMode()`**

Permite configurar un pin como entrada o salida.

En nuestro caso, utilizamos `OUTPUT` para indicar que el GPIO2 enviará señales eléctricas y controlará el LED.

Documentación: https://docs.arduino.cc/language-reference/en/functions/digital-io/pinMode/

**`digitalWrite()`**

Permite establecer el estado de un pin digital.

* `HIGH`: establece un nivel alto y enciende el LED.
* `LOW`: establece un nivel bajo y apaga el LED.

Documentación: https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalWrite/

**`delay()`**

Detiene temporalmente la ejecución del programa durante el número de milisegundos indicado.

Documentación: https://docs.arduino.cc/language-reference/en/functions/time/delay/

**`OUTPUT`, `HIGH` y `LOW`**

Son constantes utilizadas para configurar y controlar los pines digitales.

* `OUTPUT`: configura un pin como salida.
* `HIGH`: establece un nivel alto.
* `LOW`: establece un nivel bajo.

**`#define`**

Es una directiva del preprocesador que permite definir un nombre para representar un valor. En este programa se utiliza para identificar el GPIO2 mediante el nombre `LED_BUILTIN`.

### 1.10. Resultado

Después de cargar el programa correctamente, el LED azul integrado en la placa ESP32-S3 WROOM comienza a parpadear.

Permanece encendido durante un segundo y apagado durante otro segundo, repitiendo este proceso continuamente.

### 1.11. Conclusión

Con esta práctica hemos aprendido a utilizar Arduino IDE y a cargar un programa en la placa ESP32-S3. También hemos conocido las funciones principales de Arduino y hemos conseguido controlar el parpadeo de un LED.

***

## 2. Práctica 1 – LED

### 2.1. Objetivo

El objetivo de esta práctica es aprender a controlar un LED externo utilizando el pin GPIO2 de la placa ESP32-S3 WROOM.

Para ello, montaremos un circuito con una protoboard, un LED, una resistencia y cables jumper.

### 2.2. Componentes necesarios

* Placa ESP32-S3 WROOM.
* GPIO Extension Board.
* Protoboard (Breadboard).
* 1 LED.
* 1 resistencia de 220 Ω.
* Cables jumper.

### 2.3. Funcionamiento del circuito

El LED tiene dos terminales:

* **Ánodo (+):** es la pata más larga y debe conectarse al polo positivo.
* **Cátodo (-):** es la pata más corta y debe conectarse al polo negativo o GND.

La resistencia de 220 Ω se conecta en serie con el LED para limitar la corriente y evitar que se dañe.

En este circuito utilizamos el GPIO2 de la ESP32-S3 para controlar el LED.

Cuando el GPIO2 envía un nivel alto (`HIGH`), el LED se enciende. Cuando envía un nivel bajo (`LOW`), el LED se apaga.

### 2.4. Montaje del circuito

Antes de montar el circuito, desconectamos la placa ESP32-S3 de la alimentación.

Las conexiones son las siguientes:

{% stepper %}
{% step %}
### Conectamos el pin GPIO2 de la ESP32-S3 a una fila de la protoboard.
{% endstep %}

{% step %}
### Conectamos una resistencia de 220 Ω en serie con el LED.
{% endstep %}

{% step %}
### Conectamos el ánodo (pata larga) del LED hacia el GPIO2 a través de la resistencia.
{% endstep %}

{% step %}
### Conectamos el cátodo (pata corta) del LED a GND.
{% endstep %}

{% step %}
### Revisamos todas las conexiones antes de conectar la placa al ordenador.
{% endstep %}
{% endstepper %}

{% hint style="warning" %}
**Importante:** nunca debemos conectar directamente los dos polos de la alimentación ni conectar un LED sin una resistencia en serie.
{% endhint %}

### 2.5. Código utilizado

```cpp
#define LED_BUILTIN 2

void setup() {
    pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
    digitalWrite(LED_BUILTIN, HIGH);
    delay(1000);

    digitalWrite(LED_BUILTIN, LOW);
    delay(1000);
}
```

Este programa hace que el LED conectado al GPIO2 se encienda durante un segundo y se apague durante otro segundo.

### 2.6. Preguntas

<details>

<summary>1. Selecciona el extremo del jumper que está en el pin 2 y conéctalo donde dice 5V. ¿Qué ocurre con el LED? ¿Parpadea?</summary>

Al conectar el jumper a 5V, el LED recibe alimentación de forma continua en lugar de recibir las señales que genera el programa desde el GPIO2.

Por lo tanto, el LED se queda encendido de forma fija y no parpadea, siempre que esté conectado con la polaridad correcta.

</details>

<details>

<summary>2. Conecta cada cable o jumper al polo (-) o GND y al polo (+) de la pila. ¿Qué ocurre con el LED? ¿Parpadea?</summary>

Al conectar el LED directamente a una alimentación, mediante la resistencia y respetando la polaridad, la corriente circula continuamente y el LED permanece encendido.

Si invertimos la polaridad, el LED no se encenderá.

En ninguno de los dos casos parpadea, porque no estamos utilizando el programa de Arduino para alternar entre los estados HIGH y LOW.

</details>

### 2.7. Resultado

Hemos comprobado que un LED puede encenderse mediante una alimentación directa o mediante una señal controlada por la ESP32-S3.

También hemos observado que para conseguir que parpadee necesitamos un programa que cambie continuamente el estado del pin.

### 2.8. Conclusión

Con esta práctica hemos aprendido a montar un circuito básico en una protoboard y a controlar un LED externo mediante el GPIO2. También hemos comprobado la importancia de la polaridad y de utilizar una resistencia para proteger el LED.

***

## 3. Práctica 2 – Semáforo

### 3.1. Objetivo

El objetivo de esta práctica es construir un prototipo de semáforo utilizando tres LED de diferentes colores: rojo, amarillo y verde.

Los LED deben parpadear de forma intermitente y nunca deben encenderse al mismo tiempo.

Para conseguirlo, utilizaremos tres pines GPIO de la ESP32-S3 y programaremos una secuencia que controle cada LED por separado.

### 3.2. Componentes necesarios

* Placa ESP32-S3 WROOM.
* GPIO Extension Board.
* Protoboard (Breadboard).
* 1 LED rojo de 3 mm.
* 1 LED amarillo de 3 mm.
* 1 LED verde de 3 mm.
* 3 resistencias de 220 Ω.
* 3 cables jumper.

### 3.3. Diseño del circuito

Para controlar los tres LED utilizaremos los siguientes pines:

* LED rojo: GPIO2.
* LED amarillo: GPIO4.
* LED verde: GPIO5.

Cada LED tendrá su propia resistencia de 220 Ω conectada en serie.

Las conexiones serán las siguientes:

**LED rojo:**

* GPIO2 conectado a una resistencia de 220 Ω.
* Resistencia conectada al ánodo del LED rojo.
* Cátodo del LED rojo conectado a GND.

**LED amarillo:**

* GPIO4 conectado a una resistencia de 220 Ω.
* Resistencia conectada al ánodo del LED amarillo.
* Cátodo del LED amarillo conectado a GND.

**LED verde:**

* GPIO5 conectado a una resistencia de 220 Ω.
* Resistencia conectada al ánodo del LED verde.
* Cátodo del LED verde conectado a GND.

Los tres LED comparten la conexión GND.

#### Esquema de conexiones

```
ESP32-S3                 PROTOBOARD

GPIO2  -------- 220Ω -------- LED ROJO -------- GND

GPIO4  -------- 220Ω -------- LED AMARILLO ---- GND

GPIO5  -------- 220Ω -------- LED VERDE ------- GND

GND    ---------------------------------------- GND común
```

Para realizar el diseño en Draw.io, colocaremos la ESP32-S3, la protoboard, los tres LED y sus respectivas resistencias. Después, dibujaremos las conexiones siguiendo el esquema anterior.

### 3.4. Funcionamiento del semáforo

El programa controlará los tres LED de forma independiente.

La secuencia será la siguiente:

{% stepper %}
{% step %}
### El LED verde parpadea tres veces.
{% endstep %}

{% step %}
### El LED amarillo parpadea tres veces.
{% endstep %}

{% step %}
### El LED rojo parpadea tres veces.
{% endstep %}

{% step %}
### Cuando termina la secuencia, vuelve a empezar.
{% endstep %}
{% endstepper %}

Cada LED se enciende durante medio segundo y permanece apagado durante otro medio segundo.

De esta forma, nunca habrá dos LED encendidos al mismo tiempo.

### 3.5. Código utilizado

```cpp
#define LED_VERDE 15
#define LED_AZUL 2
#define LED_ROJO 4

void setup() {
    // Configuramos los tres pines como salidas digitales
    pinMode(LED_VERDE, OUTPUT);
    pinMode(LED_AZUL, OUTPUT);
    pinMode(LED_ROJO, OUTPUT);
}

void loop() {
    // 1. Luz VERDE encendida (las demás apagadas)
    digitalWrite(LED_VERDE, HIGH);
    digitalWrite(LED_AZUL, LOW);
    digitalWrite(LED_ROJO, LOW);
    delay(3000); // 3 segundos en verde

    // 2. Luz AZUL encendida (las demás apagadas)
    digitalWrite(LED_VERDE, LOW);
    digitalWrite(LED_AZUL, HIGH);
    digitalWrite(LED_ROJO, LOW);
    delay(1000); // 1 segundo en azul

    // 3. Luz ROJA encendida (las demás apagadas)
    digitalWrite(LED_VERDE, LOW);
    digitalWrite(LED_AZUL, LOW);
    digitalWrite(LED_ROJO, HIGH);
    delay(3000); // 3 segundos en rojo
}
```

### 3.6. Explicación del código

**Definición de los pines**

Utilizamos `#define` para asignar un nombre a cada pin GPIO.

De esta manera, podemos identificar fácilmente qué pin controla cada LED.

**Función `setup()`**

Se ejecuta una sola vez al iniciar la placa. Configuramos los tres pines como salidas utilizando `pinMode()`.

**Función `parpadear()`**

Esta función recibe el número del pin que queremos controlar.

Utiliza un bucle `for` para repetir tres veces el encendido y apagado del LED.

* `digitalWrite(pin, HIGH)`: enciende el LED.
* `delay(500)`: espera medio segundo.
* `digitalWrite(pin, LOW)`: apaga el LED.
* `delay(500)`: espera otro medio segundo.

**Función `loop()`**

Es la función principal que se repite continuamente.

Primero ejecuta el parpadeo del LED verde, después el amarillo y finalmente el rojo.

Como cada función termina antes de comenzar la siguiente, los LED nunca se encienden al mismo tiempo.

### 3.7. Montaje y comprobación

Antes de realizar las conexiones, desconectamos la ESP32-S3 de la alimentación.

Después:

{% stepper %}
{% step %}
### Montamos los tres LED en la protoboard.
{% endstep %}

{% step %}
### Colocamos una resistencia de 220 Ω en serie con cada LED.
{% endstep %}

{% step %}
### Conectamos cada LED al pin GPIO correspondiente.
{% endstep %}

{% step %}
### Conectamos los cátodos de los LED a GND.
{% endstep %}

{% step %}
### Revisamos que todas las conexiones sean correctas.
{% endstep %}

{% step %}
### Conectamos la placa al ordenador.
{% endstep %}

{% step %}
### Abrimos Arduino IDE y cargamos el programa.
{% endstep %}

{% step %}
### Comprobamos que los LED parpadean siguiendo el orden establecido.
{% endstep %}
{% endstepper %}

### 3.8. Resultado

Al ejecutar el programa, el semáforo comienza a funcionar automáticamente.

Primero parpadea el LED verde tres veces, después el amarillo tres veces y finalmente el rojo tres veces.

La secuencia se repite continuamente y nunca hay dos LED encendidos al mismo tiempo.



<div><figure><img src="../../.gitbook/assets/20261113_195134.jpg" alt=""><figcaption></figcaption></figure> <figure><img src="../../.gitbook/assets/20261113_193618.jpg" alt=""><figcaption></figcaption></figure></div>

{% file src="../../.gitbook/assets/20261113_193629.mp4" %}

{% file src="../../.gitbook/assets/20261113_195137.mp4" %}

### 3.9. Conclusión

Con esta práctica hemos aprendido a controlar varios LED utilizando diferentes pines GPIO de la ESP32-S3.

También hemos utilizado funciones y bucles para simplificar el código y conseguir que cada LED parpadee siguiendo un orden determinado.

***

## 4. Webgrafía

* Manual Freenove Basic Starter Kit for ESP32-S3. Capítulo 0: Blink y Capítulo 1: LED.
* Arduino – Referencia oficial de `pinMode()`: https://docs.arduino.cc/language-reference/en/functions/digital-io/pinMode/
* Arduino – Referencia oficial de `digitalWrite()`: https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalWrite/
* Arduino – Referencia oficial de `delay()`: https://docs.arduino.cc/language-reference/en/functions/time/delay/
* Arduino – Referencia del lenguaje: https://www.arduino.cc/reference/en/
