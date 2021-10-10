int mode = 0;
int button = 0;


void setup()

{
 pinMode ( 5, OUTPUT);
 pinMode ( 6, INPUT);


delay(5000);
}

void loop() { 
 
if (digitalRead(6) == HIGH);
{

 mode = 1;
  
}

if (mode = 1);

{
  digitalWrite(5, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(5, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);   
}
}