# Manuel_Maracas_Code
#include <Wire.h>
#include <Adafruit_PWMServoDriver.h>

Adafruit_PWMServoDriver pca = Adafruit_PWMServoDriver(0x40);

// ============================================================
// CONFIGURACIÓN
// ============================================================

#define BAUDRATE 9600

#define SERVO_MIN_PULSE 150
#define SERVO_MAX_PULSE 600

#define NUM_SERVOS 14

// ============================================================
// POSICIÓN DE DESCANSO
// ============================================================
int descanso[NUM_SERVOS] = {
  65,    // 0  BD1 - AGARRE MARACA DERECHA
  0,     // 1  BD2 - MUÑECA ARRIBA/ABAJO
  90,    // 2  BD3 - MUÑECA LATERAL
  90,    // 3  BD4 - CODO DERECHO
  0,     // 4  BD5 - HOMBRO LADO IZQUIERDO ESPEJO
  180,   // 5  BD6 - HOMBRO LADO DERECHO ESPEJO
  0,     // 6  BD7 - HOMBRO INTERNO DERECHO
  10,    // 7  BI1 - AGARRE MARACA IZQUIERDA
  0,     // 8  BI2 - MUÑECA ARRIBA/ABAJO
  90,    // 9  BI3 - MUÑECA LATERAL
  0,     // 10 BI4 - CODO IZQUIERDO
  0,     // 11 BI5 - HOMBRO LADO IZQUIERDO ESPEJO
  180,   // 12 BI6 - HOMBRO LADO DERECHO ESPEJO
  0      // 13 BI7 - HOMBRO INTERNO IZQUIERDO
};

// ============================================================
// MOVIMIENTO 1 (original)
// ============================================================
int movimiento1_pose1[NUM_SERVOS] = {
  65, 0, 90, 180, 0, 180, 0,
  10, 0, 90, 0,   0, 180, 0
};
int movimiento1_pose2[NUM_SERVOS] = {
  65, 0, 90, 90,  0, 180, 0,
  10, 0, 90, 180, 0, 180, 0
};

// ============================================================
// MOVIMIENTO 2 (ambos codos arriba y abajo sincronizados)
// ============================================================
int movimiento2_pose1[NUM_SERVOS] = {
  65, 0, 90, 180, 0, 180, 0,
  10, 0, 90, 180, 0, 180, 0
};
int movimiento2_pose2[NUM_SERVOS] = {
  65, 0, 90, 90,  0, 180, 0,
  10, 0, 90, 0,   0, 180, 0
};

// ============================================================
// MOVIMIENTO 3 (hombros alternando)
// ============================================================
int movimiento3_pose1[NUM_SERVOS] = {
  180, 0, 90, 90,  0, 180, 0,   // BD1 arriba
  10,  0, 90, 0,   0, 180, 0
};
int movimiento3_pose2[NUM_SERVOS] = {
  65,  0, 90, 90,  0, 180, 0,
  180, 0, 90, 0,   0, 180, 0   // BI1 arriba
};

// ============================================================
// MOVIMIENTO 4 (brazos extendidos hacia adelante y atrás)
// ============================================================
int movimiento4_pose1[NUM_SERVOS] = {
  65, 0, 180, 90, 0, 180, 0,   // BD3 adelante
  10, 0, 180, 0,  0, 180, 0    // BI3 adelante
};
int movimiento4_pose2[NUM_SERVOS] = {
  65, 0, 0, 90, 0, 180, 0,     // BD3 atrás
  10, 0, 0, 0,  0, 180, 0      // BI3 atrás
};

// ============================================================
// MOVIMIENTO 5 (movimiento circular con muñecas)
// ============================================================
int movimiento5_pose1[NUM_SERVOS] = {
  65, 180, 90, 90, 0, 180, 0,   // BD2 arriba
  10, 0,   90, 0,  0, 180, 0
};
int movimiento5_pose2[NUM_SERVOS] = {
  65, 0, 90, 90,  0, 180, 0,
  10, 180, 90, 0, 0, 180, 0    // BI2 arriba
};

// ============================================================
// MOVIMIENTO CAJÓN (simula abrir un cajón con ambos brazos)
// ============================================================
int cajon_pose1[NUM_SERVOS] = {
  65, 0, 90, 90,  0, 180, 0,
  10, 0, 90, 0,   0, 180, 0
};
int cajon_pose2[NUM_SERVOS] = {
  65, 0, 45, 45,  0, 180, 0,   // codos y hombros más cerrados
  10, 0, 45, 135, 0, 180, 0
};

// ============================================================
// TIEMPOS Y DURACIONES PARA CADA MOVIMIENTO
// ============================================================
int tiempoPose1 = 1000;
int tiempoPose2 = 800;
int tiempoPose3 = 1200;
int tiempoPose4 = 900;
int tiempoPose5 = 700;
int tiempoPoseCajon = 1500;

unsigned long duracionMovimiento1 = 15000;
unsigned long duracionMovimiento2 = 12000;
unsigned long duracionMovimiento3 = 18000;
unsigned long duracionMovimiento4 = 10000;
unsigned long duracionMovimiento5 = 14000;
unsigned long duracionMovimientoCajon = 8000;

// ============================================================
// FUNCIONES AUXILIARES
// ============================================================
void moverServo(int canal, int angulo) {
  int pulso = map(angulo, 0, 180, SERVO_MIN_PULSE, SERVO_MAX_PULSE);
  pca.setPWM(canal, 0, pulso);
}

void ejecutarPose(int pose[]) {
  for (int canal = 0; canal < NUM_SERVOS; canal++) {
    moverServo(canal, pose[canal]);
  }
}

void irADescanso() {
  Serial.println("REST");
  ejecutarPose(descanso);
  delay(500);
  Serial.println("READY");
}

// ============================================================
// MOVIMIENTO 1
// ============================================================
void movimiento1() {
  Serial.println("INICIO,MOVIMIENTO1");
  unsigned long tiempoInicio = millis();
  while (millis() - tiempoInicio < duracionMovimiento1) {
    Serial.println("M1,POSE1");
    ejecutarPose(movimiento1_pose1);
    delay(tiempoPose1);
    Serial.println("M1,POSE2");
    ejecutarPose(movimiento1_pose2);
    delay(tiempoPose1);
  }
  Serial.println("FIN,MOVIMIENTO1");
  irADescanso();
  Serial.println("DONE,UNO");
}

// ============================================================
// MOVIMIENTO 2
// ============================================================
void movimiento2() {
  Serial.println("INICIO,MOVIMIENTO2");
  unsigned long tiempoInicio = millis();
  while (millis() - tiempoInicio < duracionMovimiento2) {
    Serial.println("M2,POSE1");
    ejecutarPose(movimiento2_pose1);
    delay(tiempoPose2);
    Serial.println("M2,POSE2");
    ejecutarPose(movimiento2_pose2);
    delay(tiempoPose2);
  }
  Serial.println("FIN,MOVIMIENTO2");
  irADescanso();
  Serial.println("DONE,DOS");
}

// ============================================================
// MOVIMIENTO 3
// ============================================================
void movimiento3() {
  Serial.println("INICIO,MOVIMIENTO3");
  unsigned long tiempoInicio = millis();
  while (millis() - tiempoInicio < duracionMovimiento3) {
    Serial.println("M3,POSE1");
    ejecutarPose(movimiento3_pose1);
    delay(tiempoPose3);
    Serial.println("M3,POSE2");
    ejecutarPose(movimiento3_pose2);
    delay(tiempoPose3);
  }
  Serial.println("FIN,MOVIMIENTO3");
  irADescanso();
  Serial.println("DONE,TRES");
}

// ============================================================
// MOVIMIENTO 4
// ============================================================
void movimiento4() {
  Serial.println("INICIO,MOVIMIENTO4");
  unsigned long tiempoInicio = millis();
  while (millis() - tiempoInicio < duracionMovimiento4) {
    Serial.println("M4,POSE1");
    ejecutarPose(movimiento4_pose1);
    delay(tiempoPose4);
    Serial.println("M4,POSE2");
    ejecutarPose(movimiento4_pose2);
    delay(tiempoPose4);
  }
  Serial.println("FIN,MOVIMIENTO4");
  irADescanso();
  Serial.println("DONE,CUATRO");
}

// ============================================================
// MOVIMIENTO 5
// ============================================================
void movimiento5() {
  Serial.println("INICIO,MOVIMIENTO5");
  unsigned long tiempoInicio = millis();
  while (millis() - tiempoInicio < duracionMovimiento5) {
    Serial.println("M5,POSE1");
    ejecutarPose(movimiento5_pose1);
    delay(tiempoPose5);
    Serial.println("M5,POSE2");
    ejecutarPose(movimiento5_pose2);
    delay(tiempoPose5);
  }
  Serial.println("FIN,MOVIMIENTO5");
  irADescanso();
  Serial.println("DONE,CINCO");
}

// ============================================================
// MOVIMIENTO CAJÓN
// ============================================================
void movimientoCajon() {
  Serial.println("INICIO,CAJON");
  unsigned long tiempoInicio = millis();
  while (millis() - tiempoInicio < duracionMovimientoCajon) {
    Serial.println("CAJON,POSE1");
    ejecutarPose(cajon_pose1);
    delay(tiempoPoseCajon);
    Serial.println("CAJON,POSE2");
    ejecutarPose(cajon_pose2);
    delay(tiempoPoseCajon);
  }
  Serial.println("FIN,CAJON");
  irADescanso();
  Serial.println("DONE,CAJON");
}

// ============================================================
// SETUP
// ============================================================
void setup() {
  Serial.begin(BAUDRATE);
  pca.begin();
  pca.setPWMFreq(50);
  delay(500);
  irADescanso();
}

// ============================================================
// LOOP  (con mensajes de confirmación al recibir comandos)
// ============================================================
void loop() {
  if (Serial.available()) {
    String comando = Serial.readString();
    comando.trim();
    comando.toLowerCase();

    if (comando == "uno") {
      Serial.println("RECIBIDO: uno -> Ejecutando movimiento 1");
      movimiento1();
    }
    else if (comando == "dos") {
      Serial.println("RECIBIDO: dos -> Ejecutando movimiento 2");
      movimiento2();
    }
    else if (comando == "tres") {
      Serial.println("RECIBIDO: tres -> Ejecutando movimiento 3");
      movimiento3();
    }
    else if (comando == "cuatro") {
      Serial.println("RECIBIDO: cuatro -> Ejecutando movimiento 4");
      movimiento4();
    }
    else if (comando == "cinco") {
      Serial.println("RECIBIDO: cinco -> Ejecutando movimiento 5");
      movimiento5();
    }
    else if (comando == "cajon") {
      Serial.println("RECIBIDO: cajon -> Ejecutando movimiento Cajón");
      movimientoCajon();
    }
    else if (comando == "rest") {
      Serial.println("RECIBIDO: rest -> Volviendo a descanso");
      irADescanso();
    }
    else {
      Serial.print("COMANDO DESCONOCIDO: ");
      Serial.println(comando);
    }
  }
}
