int sensor_pin = A0;     // signal from the capacitive soil moisture sensor
int output_value;        // value of soil moisture
int pump = 8;            // digital pin where the relay is plugged in
int threshold = 8;       // threshold value to trigger pump

void setup() {
  Serial.begin(9600);
  pinMode(sensor_pin, INPUT);   // setup for the soil moisture sensor
  pinMode(pump, OUTPUT);        // setup for the pump
  Serial.println("Reading From the Sensor ...");
  delay(1000);
}

void loop() {

  output_value = analogRead(sensor_pin);   // gets the value from the sensor
  output_value = map(output_value, 550, 0, 0, 100); // convert to percentage

  Serial.print("Moisture: ");
  Serial.print(output_value);
  Serial.println("%");

  // delay(300000); // wait 5 minutes (use after testing)
  delay(1000);     // check every 1 second (for testing)

  if (output_value < threshold) {   // if soil is dry
    digitalWrite(pump, HIGH);
    Serial.println("pump on");
    delay(1000); // run pump for 1 second
  } else {
    digitalWrite(pump, LOW);
    Serial.println("pump off");
    delay(1000); // wait 1 second
  }
}
