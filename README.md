# Arquitetura de Computadores

Projeto prático da disciplina **Arquitetura de Computadores**.

## Integrantes

- **Raí Lamper de Avila** — 202402627279 — TA  
- **Guilherme Braz Martinelli Amaro** — 202502580835 — TA  
- **Ricardo Magalhães de Bello Costa** — 202501000053 — TA  
- **Davi C. dos Santos** — 202502165676 — TA  
- **Gabriel de Aguiar da Pureza** — 202501270001 — TA

---

## Descrição do Projeto

O projeto utiliza um **Arduino** com os seguintes componentes:

- Teclado 4x4
- Joystick analógico
- Sensor Ultrassônico
- Sensor de Nível de Água

Através do **joystick**, o usuário seleciona um modo de operação. O sistema faz a leitura dos sensores e exibe os dados no **monitor serial**. Modos disponíveis:

1. **Contínuo** — Leituras automáticas a cada segundo
2. **Sob Demanda** — Leituras manuais ao pressionar `*`
3. **Teste** — Diagnóstico dos sensores

---

##  Código-Fonte

```cpp
//Raí Lamper de Avila — 202402627279 — TA  
//Guilherme Braz Martinelli Amaro — 202502580835 — TA  
//Ricardo Magalhães de Bello Costa — 202501000053 — TA  
//Davi C. dos Santos — 202502165676 — TA  
//Gabriel de Aguiar da Pureza — 202501270001 — TA

#include <Keypad.h>

// --- Configuração do Teclado 4x4 ---
const byte ROWS = 4;
const byte COLS = 4;
char keys[ROWS][COLS] = {
  {'1', '2', '3', 'A'},
  {'4', '5', '6', 'B'},
  {'7', '8', '9', 'C'},
  {'*', '0', '#', 'D'}
};
byte rowPins[ROWS] = {9, 8, 7, 6};
byte colPins[COLS] = {5, 4, 3, 2};
Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

// --- Joystick ---
const int joyXPin = A0;
const int joyYPin = A1;

// --- Sensor Ultrassônico ---
const int trigPin = 11;
const int echoPin = 12;

// --- Sensor de Nível de Água ---
const int waterPin = A2;

// --- Variáveis Globais ---
int mode = 0;
float distanceLimit = 50.0;
int waterLevelLimit = 700;
unsigned long lastReadTime = 0;

void setup() {
  Serial.begin(9600);
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  pinMode(waterPin, INPUT);
  Serial.println("Sistema iniciado. Use o joystick para escolher o modo.");
}

void loop() {
  leJoystick();
  if (mode != 0) {
    leTeclado();
    leSensores();
    exibeResultados();
  }
  delay(100);
}

// --- Leitura do Joystick ---
void leJoystick() {
  int xValue = analogRead(joyXPin);
  int yValue = analogRead(joyYPin);

  Serial.print("Joystick X: ");
  Serial.print(xValue);
  Serial.print(" | Y: ");
  Serial.println(yValue);

  if (mode == 0) {
    if (xValue < 200) {
      Serial.println("Modo contínuo selecionado. Confirme com '#'.");
      mode = 1;
    } else if (xValue > 800) {
      Serial.println("Modo sob demanda selecionado. Confirme com '#'.");
      mode = 2;
    } else if (yValue > 800) {
      Serial.println("Modo teste selecionado. Confirme com '#'.");
      mode = 3;
    }
  }
}

// --- Leitura do Teclado ---
void leTeclado() {
  char key = keypad.getKey();
  if (key) {
    Serial.print("Tecla pressionada: ");
    Serial.println(key);

    if (key == '#' && mode != 0) {
      Serial.print("Modo ");
      if (mode == 1) Serial.println("contínuo selecionado.");
      else if (mode == 2) Serial.println("sob demanda selecionado.");
      else if (mode == 3) Serial.println("teste selecionado.");
    }

    static String input = "";
    if (key >= '0' && key <= '9') {
      input += key;
      if (input.length() == 2) {
        distanceLimit = input.toInt();
        Serial.print("Parâmetro atualizado: distância crítica = ");
        Serial.print(distanceLimit);
        Serial.println(" cm.");
        input = "";
      }
    }

    if (key == '*' && mode == 2) {
      leSensores();
    }
  }
}

// --- Leitura dos Sensores ---
void leSensores() {
  if (mode == 1 && millis() - lastReadTime < 1000) return;

  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  long duration = pulseIn(echoPin, HIGH);
  float distance = duration * 0.034 / 2;

  int waterLevel = analogRead(waterPin);

  if (distance < distanceLimit) {
    Serial.println("ALERTA: distância inferior ao limite!");
  }
  if (waterLevel > waterLevelLimit) {
    Serial.println("ALERTA: nível de água crítico!");
  }

  if (mode == 1 || mode == 2) {
    Serial.print("Distância: ");
    Serial.print(distance);
    Serial.println(" cm");
    Serial.print("Nível de água: ");
    Serial.println(waterLevel);
  } else if (mode == 3) {
    Serial.print("Sensor de distância OK – leitura atual: ");
    Serial.print(distance);
    Serial.println(" cm");
    Serial.print("Sensor de nível de água OK – leitura atual: ");
    Serial.println(waterLevel);
  }

  lastReadTime = millis();
}

// --- Exibição de Resultados ---
void exibeResultados() {
  // Exibido durante leSensores()
}
