# A3 – LED RGB

## Introducción

En estas dos actividades vamos a utilizar un **LED RGB** conectado a la placa ESP32-S3 para generar distintos colores mediante programación. A diferencia de un LED normal de un solo color, un LED RGB integra en su interior<img width="640" height="480" alt="20261211_191805" src="https://github.com/user-attachments/assets/95578e13-2b84-498b-8745-627dd470bd27" />
<img width="640" height="480" alt="20261211_191702" src="https://github.com/user-attachments/assets/b6fc695e-ab00-450f-8935-1121d4584b31" />


 tres diodos independientes (**rojo**, **verde** y **azul**) que permiten crear miles de combinaciones al mezclar su intensidad.

Para controlar el brillo de cada color utilizaremos señales **PWM (Modulación por Ancho de Pulso)** en tres pines de salida de la placa:

- **Canal Rojo (R):** GPIO15.
- **Canal Verde (G):** GPIO2.
- **Canal Azul (B):** GPIO4.

También necesitaremos una placa ESP32-S3, una GPIO Extension Board, una protoboard, un LED RGB de 4 patas (ánodo común), tres resistencias de 220 Ω y cables jumper.

> El LED RGB del kit es de **ánodo común**, lo que significa que su pata más larga va conectada a **3.3V** y cada color se enciende con lógica inversa (`255 - valor`).

---

## Actividad 1 – Colores aleatorios (Random Color)

### Objetivo

El objetivo es programar la placa ESP32-S3 para que el LED RGB cambie de color automáticamente cada segundo generando combinaciones aleatorias de rojo, verde y azul.

### Conexiones

- Conectamos la **pata más larga** del LED RGB (ánodo común) directamente al pin **3.3V**.
- Conectamos la pata del **canal Rojo** al **GPIO15**, utilizando una resistencia de **220 Ω** en serie.
- Conectamos la pata del **canal Verde** al **GPIO2**, utilizando una resistencia de **220 Ω** en serie.
- Conectamos la pata del **canal Azul** al **GPIO4**, utilizando una resistencia de **220 Ω** en serie.

### Código

```cpp
const byte ledPins[] = {15, 2, 4};

int red, green, blue;

void setup() {
  for (int i = 0; i < 3; i++) {
    ledcAttach(ledPins[i], 1000, 8);
  }
}

void loop() {
  red = random(0, 256);
  green = random(0, 256);
  blue = random(0, 256);

  setColor(red, green, blue);
  delay(1000);
}

void setColor(byte r, byte g, byte b) {
  ledcWrite(ledPins[0], 255 - r);
  ledcWrite(ledPins[1], 255 - g);
  ledcWrite(ledPins[2], 255 - b);
}
```

### Explicación del código

- `const byte ledPins[] = {15, 2, 4};` guarda en un array los tres pines GPIO conectados a los colores rojo, verde y azul.
- `ledcAttach(ledPins[i], 1000, 8);` configura cada pin en modo PWM a una frecuencia de 1000 Hz y una resolución de 8 bits (valores de `0` a `255`).
- `random(0, 256)` genera un número aleatorio entre `0` y `255` para cada uno de los tres canales.
- `setColor(red, green, blue)` llama a la función encargada de aplicar los niveles de brillo al LED.
- `ledcWrite(ledPins[0], 255 - r);` escribe el valor PWM invertido en el pin correspondiente debido a que el LED es de ánodo común.
- `delay(1000)` mantiene cada color encendido durante 1 segundo antes de generar el siguiente.

### Funcionamiento

Al ejecutar el programa, la placa calcula tres valores aleatorios cada segundo y ajusta la intensidad de cada canal del LED RGB. De esta forma, el LED va mostrando distintos colores (como rojo, verde, azul, amarillo, cian, magenta o blanco) de manera continua.

---

## Actividad 2 – Degradado Arcoíris (Gradient Color)

### Objetivo

En esta actividad utilizamos el mismo montaje del LED RGB, pero cambiamos el programa para conseguir una transición suave y progresiva por toda la gama de colores del espectro, creando un efecto arcoíris continuo.

### Conexiones

El montaje utiliza exactamente las mismas conexiones que la actividad anterior:

- **Ánodo común (pata larga):** 3.3V.
- **Canal Rojo:** GPIO15, con una resistencia de 220 Ω en serie.
- **Canal Verde:** GPIO2, con una resistencia de 220 Ω en serie.
- **Canal Azul:** GPIO4, con una resistencia de 220 Ω en serie.

### Código

```cpp
const byte ledPins[] = {15, 2, 4};

void setup() {
  for (int i = 0; i < 3; i++) {
    ledcAttach(ledPins[i], 1000, 8);
  }
}

void loop() {
  for (int i = 0; i < 256; i++) {
    long color = wheel(i);
    setColor((color >> 16) & 0xFF, (color >> 8) & 0xFF, color & 0xFF);
    delay(20);
  }
}

void setColor(byte r, byte g, byte b) {
  ledcWrite(ledPins[0], 255 - r);
  ledcWrite(ledPins[1], 255 - g);
  ledcWrite(ledPins[2], 255 - b);
}

long wheel(int pos) {
  long WheelPos = pos % 0xff;
  if (WheelPos < 85) {
    return ((255 - WheelPos * 3) << 16) | ((WheelPos * 3) << 8);
  } else if (WheelPos < 170) {
    WheelPos -= 85;
    return (((255 - WheelPos * 3) << 8) | (WheelPos * 3));
  } else {
    WheelPos -= 170;
    return ((WheelPos * 3) << 16 | (255 - WheelPos * 3));
  }
}
```

### Explicación del código

- El bucle `for (int i = 0; i < 256; i++)` recorre de forma secuencial las 256 posiciones de la rueda de color.
- `wheel(i)` es una función matemática que calcula la mezcla exacta de rojo, verde y azul correspondiente a cada paso del degradado.
- `(color >> 16) & 0xFF` extrae los valores individuales de cada color mediante desplazamiento de bits para enviarlos a `setColor()`.
- `delay(20)` establece una pausa de 20 milisegundos entre cada tono para que el cambio de color sea fluido y visible.

### ¿Qué es la señal PWM?

La **Modulación por Ancho de Pulso (PWM)** es una técnica que permite regular la potencia entregada a un componente digital encendiendo y apagando la señal a gran velocidad. Variando la proporción de tiempo que la señal permanece activa (entre `0` y `255`), conseguimos regular el brillo de cada color del LED RGB sin necesidad de una salida analógica real.

### Funcionamiento

En lugar de saltar bruscamente de un color a otro, el LED RGB va variando suavemente su tonalidad pasando de rojo a amarillo, verde, cian, azul y magenta en un ciclo continuo.

---

## Diferencias entre las dos actividades

| Actividad | Funcionamiento |
|---|---|
| Colores aleatorios | El LED cambia bruscamente a un color generado al azar cada segundo. |
| Degradado arcoíris | El LED recorre suavemente toda la gama de colores de forma continua mediante una rueda de color. |

## Conclusión

Con estas dos actividades hemos aprendido a controlar un LED RGB utilizando señales PWM en la placa ESP32-S3. Hemos comprendido cómo funciona un componente de ánodo común y cómo combinar tres canales independientes (rojo, verde y azul) para generar tanto colores aleatorios como transiciones suaves de degradado.






<div>
  <figure><img src="../../.gitbook/assets/20261211_191702.gif" alt="Demostración 1"><figcaption></figcaption></figure>
  <figure><img src="../../.gitbook/assets/20261211_191805.gif" alt="Demostración 2"><figcaption></figcaption></figure>
</div>


<img width="3000" height="4000" alt="20261211_191801" src="https://github.com/user-attachments/assets/910bdd24-0f69-4497-af94-28fe42fcc116" />
<img width="3000" height="4000" alt="20261211_191659" src="https://github.com/user-attachments/assets/3ba28d77-2745-407d-ba6c-ddd271890aaa" />

