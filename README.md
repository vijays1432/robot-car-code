# robot-car-code
#include <SoftwareSerial.h>

SoftwareSerial BT(10, 11); // RX, TX

char data;

void setup() {
  BT.begin(9600);

  pinMode(4, OUTPUT); // IN1
  pinMode(5, OUTPUT); // IN2
  pinMode(6, OUTPUT); // IN3
  pinMode(7, OUTPUT); // IN4
}

void loop() {
  if (BT.available()) {
    data = BT.read();

    if (data == 'F') { // Forward
      digitalWrite(4, HIGH);
      digitalWrite(5, LOW);
      digitalWrite(6, HIGH);
      digitalWrite(7, LOW);
    }

    else if (data == 'B') { // Backward
      digitalWrite(4, LOW);
      digitalWrite(5, HIGH);
      digitalWrite(6, LOW);
      digitalWrite(7, HIGH);
    }

    else if (data == 'L') { // Left
      digitalWrite(4, HIGH);
      digitalWrite(5, LOW);
      digitalWrite(6, LOW);
      digitalWrite(7, HIGH);
    }

    else if (data == 'R') { // Right
      digitalWrite(4, LOW);
      digitalWrite(5, HIGH);
      digitalWrite(6, HIGH);
      digitalWrite(7, LOW);
    }

    else if (data == 'S') { // Stop
      digitalWrite(4, LOW);
      digitalWrite(5, LOW);
      digitalWrite(6, LOW);
      digitalWrite(7, LOW);
    }
  }
}
