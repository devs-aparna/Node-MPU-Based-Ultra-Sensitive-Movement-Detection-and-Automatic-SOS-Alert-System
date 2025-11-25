# Node-MPU-Based-Ultra-Sensitive-Movement-Detection-and-Automatic-SOS-Alert-System
The aim of this project is to design an ultra-sensitive movement detection system using NodeMCU and MPU6050 that can accurately identify abnormal motion events such as falls or crashes and automatically trigger an SOS alert

    #include <Wire.h>
    #include <MPU6050.h>


    MPU6050 mpu;
    const int buzzerPin = D5;
    const int ledPin = D6;


    int16_t ax, ay, az;

    long baseline = 0;  
    long movementThreshold = 900; // change if needed


    void setup() {
       Wire.begin(D2, D1);
       Serial.begin(9600);

       pinMode(buzzerPin, OUTPUT);
       pinMode(ledPin, OUTPUT);

       mpu.initialize();


     Serial.println("Calibrating... keep still.");
     long sum = 0;
     for (int i = 0; i < 150; i++)
     {
      mpu.getAcceleration(&ax, &ay, &az);
      long mag = sqrt((long)ax*ax + (long)ay*ay + (long)az*az);
      sum += mag;
      delay(10);
     }


     baseline = sum / 150;
     Serial.print("Baseline: "); Serial.println(baseline);
    }


    void loop() 
    {
     mpu.getAcceleration(&ax, &ay, &az);


    long mag = sqrt((long)ax*ax + (long)ay*ay + (long)az*az);
    long delta = abs(mag - baseline);


    Serial.print("MAG: "); Serial.print(mag);
    Serial.print(" DELTA: "); Serial.println(delta);


    if (delta > movementThreshold) 
    {
      tone(buzzerPin, 2000);
      digitalWrite(ledPin, HIGH);
      delay(300);
      noTone(buzzerPin);
      digitalWrite(ledPin, LOW);
      delay(500);
     }


     delay(50);
    }
