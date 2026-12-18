

# A4 – LED Bar

## Introducción

En estas dos actividades vamos a controlar una **barra de 10 LEDs (LED Bar Graph)** conectada a la placa ESP32-S3. Para gestionar múltiples salidas sin repetir código utilizaremos **arrays (vectores)** y **bucles `for`**, combinándolos en la segunda actividad con un **pulsador** para controlar manualmente el desplazamiento de la luz.

Para el montaje utilizaremos los siguientes pines:

- **Barra de 10 LEDs (en orden):** GPIO 23, 22, 21, 19, 18, 5, 4, 0, 2 y 15.
- **Botón (señal):** GPIO 13.
- **Botón (referencia GND):** GPIO 14.

También necesitaremos una placa ESP32-S3, una GPIO Extension Board, una protoboard, 1 módulo LED Bar de 10 segmentos, 10 resistencias de 220 Ω, 1 pulsador y cables jumper.

---

## Actividad 1 – Barrido secuencial automático (LED Bar)

### Objetivo

El objetivo es programar la placa ESP32-S3 para encender y apagar los 10 LEDs de la barra de forma secuencial, creando un efecto automático de desplazamiento de un extremo a otro continuamente.

### Conexiones

- Conectamos los **10 cátodos** (lado negativo de la LED Bar) al raíl **GND** de la protoboard.
- Conectamos cada uno de los **10 ánodos** a su correspondiente pin GPIO (`23, 22, 21, 19, 18, 5, 4, 0, 2, 15`) utilizando una resistencia de **220 Ω** en serie para cada LED.

### Código

```cpp
byte ledPins[] = {23, 22, 21, 19, 18, 5, 4, 0, 2, 15};
int ledCounts;

void setup() {
  ledCounts = sizeof(ledPins);
  for (int i = 0; i < ledCounts; i++) {
    pinMode(ledPins[i], OUTPUT);
  }
}

void loop() {
  for (int i = 0; i < ledCounts; i++) {
    digitalWrite(ledPins[i], HIGH);
    delay(100);
    digitalWrite(ledPins[i], LOW);
  }

  for (int i = ledCounts - 1; i >= 0; i--) {
    digitalWrite(ledPins[i], HIGH);
    delay(100);
    digitalWrite(ledPins[i], LOW);
  }
}
```

### Explicación del código

- `byte ledPins[] = {...};` guarda en un array los 10 pines GPIO conectados a la barra de LEDs en orden.
- `ledCounts = sizeof(ledPins);` calcula automáticamente el número total de LEDs (`10`).
- `for (int i = 0; i < ledCounts; i++)` recorre los pines del primero (`0`) al último (`9`) para configurarlos como salida (`OUTPUT`) en el `setup()` y encenderlos uno tras otro en el `loop()`.
- `for (int i = ledCounts - 1; i >= 0; i--)` recorre el array en sentido inverso para que la luz regrese al inicio.
- `delay(100)` mantiene cada LED encendido durante 100 milisegundos antes de pasar al siguiente.

### Funcionamiento

Al ejecutar el programa, la luz recorre los 10 LEDs de forma continua en un movimiento automático de ida y vuelta.

---

## Actividad 2 – Control de la LED Bar con pulsador

### Objetivo

En esta segunda actividad añadimos un **pulsador** al montaje anterior para controlar el avance de la luz de forma manual: cada vez que se presiona el botón, la luz salta al siguiente LED de la barra.

### Conexiones

- Mantenemos las mismas conexiones de la **LED Bar** con sus 10 resistencias de **220 Ω** a `GND`.
- Colocamos el pulsador cruzando la ranura central de la protoboard: conectamos el **GPIO 13** a una pata del botón y el **GPIO 14** a la pata opuesta.

### Código

```cpp
byte ledPins[] = {23, 22, 21, 19, 18, 5, 4, 0, 2, 15};
const int PIN_BUTTON = 13;
const int PIN_GND    = 14;

int ledCounts;
int posicion = 0;

void setup() {
  ledCounts = sizeof(ledPins);
  for (int i = 0; i < ledCounts; i++) {
    pinMode(ledPins[i], OUTPUT);
  }

  pinMode(PIN_GND, OUTPUT);
  digitalWrite(PIN_GND, LOW);
  pinMode(PIN_BUTTON, INPUT_PULLUP);

  digitalWrite(ledPins[posicion], HIGH);
}

void loop() {
  if (digitalRead(PIN_BUTTON) == LOW) {
    delay(50);
    if (digitalRead(PIN_BUTTON) == LOW) {
      digitalWrite(ledPins[posicion], LOW);
      posicion++;
      if (posicion >= ledCounts) {
        posicion = 0;
      }
      digitalWrite(ledPins[posicion], HIGH);
      while (digitalRead(PIN_BUTTON) == LOW);
      delay(50);
    }
  }
}
```

### Explicación del código

- `pinMode(PIN_GND, OUTPUT); digitalWrite(PIN_GND, LOW);` configura el GPIO 14 en nivel bajo para actuar como referencia negativa (`GND`) del botón.
- `pinMode(PIN_BUTTON, INPUT_PULLUP);` activa la resistencia pull-up interna del GPIO 13, manteniéndolo en `HIGH` mientras no se pulsa y pasando a `LOW` al presionar.
- `posicion` es una variable entera que almacena el índice del LED que está encendido en cada momento (empezando en `0`).
- `delay(50)` y `while (digitalRead(PIN_BUTTON) == LOW);` evitan el efecto rebote mecánico del pulsador y aseguran que la luz avance solo una posición por cada pulsación.

### Funcionamiento

Al encender la placa se ilumina el primer LED de la barra. Cada vez que pulsamos el botón, el LED actual se apaga y se enciende el siguiente; al llegar al décimo LED, la siguiente pulsación reinicia el ciclo desde el primero.

---

## Preguntas teóricas

1. **¿Qué es un array (vector) y por qué es útil en esta práctica?**
   - Un **array** es una estructura de datos que permite almacenar una colección de valores del mismo tipo (en este caso, los 10 números de pin GPIO) bajo un único nombre, accediendo a cada elemento mediante su índice (empezando desde `0`). Es muy útil porque evita declarar 10 variables distintas y permite controlar todos los LEDs con pocas líneas de código.

2. **¿Para qué sirve la instrucción `sizeof(ledPins)` en el `setup()`?**
   - Calcula el tamaño total en bytes que ocupa el array `ledPins`. Como cada dato de tipo `byte` ocupa exactamente 1 byte en memoria, `sizeof(ledPins)` devuelve el número total de LEDs (`10`), haciendo que el programa se adapte automáticamente si añadimos o quitamos LEDs en el futuro.

3. **¿Cómo funciona el bucle `for` para recorrer los LEDs de ida y de vuelta?**
   - En el barrido de ida (`for (int i = 0; i < ledCounts; i++)`), el contador `i` empieza en `0` y va sumando `1` hasta llegar a `9`. En el barrido de vuelta (`for (int i = ledCounts - 1; i >= 0; i--)`), el contador empieza en `9` (`10 - 1`) y va restando `1` hasta volver a `0`, invirtiendo el sentido de la luz.

4. **¿Por qué es importante poner una resistencia de 220 Ω en cada uno de los 10 LEDs en lugar de usar una sola resistencia común para todos?**
   - Porque cada LED individual necesita limitar la corriente que pasa por él para no quemarse. Si se usara una única resistencia común en el lado negativo (`GND`), la intensidad de la luz cambiaría según cuántos LEDs estuvieran encendidos a la vez y se repartiría la corriente de forma desigual.

5. **¿Qué ventaja tiene usar `INPUT_PULLUP` en el pin del botón?**
   - Activa una resistencia interna dentro del propio microcontrolador ESP32-S3 conectada a **3.3V**. Esto garantiza que el pin lea un estado estable (`HIGH`) cuando el botón no está presionado y pase a `LOW` al pulsar, ahorrándonos tener que montar resistencias externas en la protoboard.

---

## Diferencias entre las dos actividades

| Actividad | Funcionamiento |
|---|---|
| Barrido automático | Los 10 LEDs se encienden y apagan solos de forma continua en un ciclo de ida y vuelta. |
| Control con botón | El avance de la luz depende de la entrada digital del usuario mediante el pulsador. |

## Conclusión

Con estas dos actividades hemos aprendido a gestionar múltiples salidas digitales mediante arrays y bucles `for`, además de integrar una entrada digital con resistencia pull-up interna para controlar el desplazamiento de la barra de LEDs manualmente.
## Resultados

![Montaje 1](../../.gitbook/assets/20261218_181710.jpg)

![Montaje 2](../../.gitbook/assets/20261218_180721.jpg)

### Vídeos de demostración

- [Ver vídeo 1 – Demostración 1](https://drive.google.com/file/d/1iFXO3RDrAZQmsQj04U5FN6xQ0x66sHt4/view?usp=sharing)
- [Ver vídeo 2 – Demostración 2](https://drive.google.com/file/d/1pJEGztH6Lcc9La1hiqc9P8bdfiTXZyiQ/view?usp=sharing)


