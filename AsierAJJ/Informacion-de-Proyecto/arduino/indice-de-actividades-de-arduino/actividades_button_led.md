
# A2-led+button

## Introducción

En estas dos actividades vamos a utilizar un botón para controlar un LED conectado a la placa ESP32. El botón funciona como una **entrada**, porque envía información a la placa cuando lo pulsamos, mientras que el LED es una **salida**, porque la placa controla cuándo se enciende y se apaga.

Para las dos prácticas utilizaremos los mismos pines:

- **LED rojo:** GPIO2.
- **Botón:** GPIO13.

También necesitaremos una placa ESP32, una GPIO Extension Board, una protoboard, un LED, un botón, una resistencia de 220 Ω para el LED, una resistencia de 10 kΩ para el botón y cables jumper.

> Las conexiones indicadas corresponden a los códigos de esta actividad. Como el programa configura el botón con `INPUT`, el circuito debe incluir la resistencia externa de 10 kΩ para mantener estable la lectura del pin.

---

## Actividad 1 – Button & LED

### Objetivo

El objetivo es controlar el LED mediante un botón. Cuando mantenemos pulsado el botón, el LED se enciende; cuando lo soltamos, se apaga.

### Conexiones

- Conectamos el LED al **GPIO2**, utilizando una resistencia de **220 Ω** en serie.
- Conectamos el botón al **GPIO13**.
- Montamos la resistencia de **10 kΩ** del circuito del botón para mantener un estado estable cuando no está pulsado.
- Conectamos el circuito a la alimentación y a GND según el esquema de montaje.

El botón tiene cuatro patas, pero las dos patas de cada lado están conectadas entre sí internamente. Por eso, debe colocarse atravesando la ranura central de la protoboard para que al pulsarlo se unan los contactos de lados opuestos.

### Código

```cpp
#define PIN_LED 2
#define PIN_BUTTON 13

void setup() {
  pinMode(PIN_LED, OUTPUT);
  pinMode(PIN_BUTTON, INPUT);
}

void loop() {
  if (digitalRead(PIN_BUTTON) == LOW) {
    digitalWrite(PIN_LED, HIGH);
  }
  else {
    digitalWrite(PIN_LED, LOW);
  }
}
```

### Explicación del código

- `#define PIN_LED 2` indica que el LED está conectado al GPIO2.
- `#define PIN_BUTTON 13` indica que el botón está conectado al GPIO13.
- `pinMode(PIN_LED, OUTPUT)` configura el pin del LED como salida.
- `pinMode(PIN_BUTTON, INPUT)` configura el pin del botón como entrada.
- `digitalRead(PIN_BUTTON)` lee el estado del botón.
- `if` comprueba si el botón está pulsado. En este montaje, cuando se pulsa, la lectura es `LOW`.
- `digitalWrite(PIN_LED, HIGH)` enciende el LED.
- `digitalWrite(PIN_LED, LOW)` apaga el LED.

### Funcionamiento

Cuando no pulsamos el botón, el LED permanece apagado. Al pulsarlo, la entrada cambia a `LOW` y el programa enciende el LED. Cuando soltamos el botón, el LED vuelve a apagarse.

---

## Actividad 2 – Mini Table Lamp

### Objetivo

En esta actividad utilizamos el mismo LED y el mismo botón, pero cambiamos su funcionamiento. Ahora el LED cambia de estado cada vez que pulsamos el botón: si está apagado se enciende y, si está encendido, se apaga.

De esta manera, no hace falta mantener el botón pulsado para que el LED permanezca encendido.

### Conexiones

El montaje utiliza las mismas conexiones que la actividad anterior:

- **LED:** GPIO2, con una resistencia de 220 Ω en serie.
- **Botón:** GPIO13.
- **Resistencia del botón:** 10 kΩ, según el circuito de entrada utilizado.
- Alimentación y GND conectados siguiendo el esquema.

### Código

```cpp
#define PIN_LED 2
#define PIN_BUTTON 13

int lastButtonState = HIGH;

void setup() {
    pinMode(PIN_LED, OUTPUT);
    pinMode(PIN_BUTTON, INPUT);
}

void loop() {
    int buttonState = digitalRead(PIN_BUTTON);

    if (buttonState == LOW && lastButtonState == HIGH) {
        delay(50);

        if (digitalRead(PIN_BUTTON) == LOW) {
            reverseGPIO(PIN_LED);
        }
    }

    lastButtonState = buttonState;
}

void reverseGPIO(int pin) {
    digitalWrite(pin, !digitalRead(pin));
}
```

### Explicación del código

- `lastButtonState` guarda el estado anterior del botón. Empieza en `HIGH`.
- `buttonState` guarda el estado actual que se lee del botón.
- La condición `buttonState == LOW && lastButtonState == HIGH` detecta el momento en el que se pulsa el botón, es decir, cuando pasa de `HIGH` a `LOW`.
- `delay(50)` espera 50 milisegundos para reducir los problemas causados por el rebote mecánico del botón.
- Después de la espera, se vuelve a leer el botón para comprobar que continúa pulsado.
- `reverseGPIO(PIN_LED)` llama a una función que cambia el estado del LED.
- `lastButtonState = buttonState` guarda el estado actual para compararlo en la siguiente repetición del programa.

### La función `reverseGPIO()`

```cpp
void reverseGPIO(int pin) {
    digitalWrite(pin, !digitalRead(pin));
}
```

Esta función lee el estado actual del pin y escribe el contrario. El símbolo `!` significa negación:

- Si el LED está apagado (`LOW`), lo enciende (`HIGH`).
- Si el LED está encendido (`HIGH`), lo apaga (`LOW`).

### ¿Qué es el rebote del botón?

Al pulsar un botón físico, sus contactos pueden abrirse y cerrarse varias veces durante unos instantes antes de quedar estables. Esto se conoce como **rebote** y puede provocar que el programa detecte varias pulsaciones cuando solo hemos pulsado una vez.

En este código se utiliza una espera de 50 milisegundos y se vuelve a comprobar el estado del botón para reducir este problema.

### Funcionamiento

La primera vez que pulsamos el botón, el LED cambia de apagado a encendido. Si volvemos a pulsarlo, cambia de encendido a apagado. El LED mantiene su estado aunque soltemos el botón.

---

## Diferencias entre las dos actividades

| Actividad | Funcionamiento |
|---|---|
| Button & LED | El LED está encendido mientras mantenemos pulsado el botón. |
| Mini Table Lamp | Cada pulsación cambia el estado del LED y este permanece así hasta la siguiente pulsación. |

## Conclusión

Con estas dos actividades hemos aprendido a utilizar un botón como entrada para controlar un LED. En la primera práctica, el LED depende de si mantenemos pulsado el botón. En la segunda, hemos conseguido que cada pulsación cambie el estado del LED y que este se mantenga encendido o apagado. También hemos utilizado una condición `if`, una función propia y una pequeña espera para reducir el efecto rebote del botón.






<img width="3000" height="4000" alt="20261127_192529 (2)" src="https://github.com/user-attachments/assets/e92d7388-3cbf-49f6-aa81-a38f8e8dcdae" />
<img width="3000" height="4000" alt="20261127_192712 (1)" src="https://github.com/user-attachments/assets/06fa5b24-3f59-4b71-827f-ab97435a49c8" />
