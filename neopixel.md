#include <Adafruit_NeoPixel.h>
#ifdef __AVR__
#include <avr/power.h> // Required for 16 MHz Adafruit Trinket
#endif

#define PIN      6
#define NUMPIXELS 16
int tempo=500;

Adafruit_NeoPixel pixels(NUMPIXELS, PIN, NEO_GRB + NEO_KHZ800);

#define DELAYVAL 500 // Time (in milliseconds) to pause between pixels

void setup() {
pixels.begin();
}

void loop() {
pixels.clear();
pixels.setBrightness(10);
pixels.setPixelColor(0, pixels.Color(0, 0, 0));
pixels.setPixelColor(1, pixels.Color(0, 0, 0));
pixels.setPixelColor(2, pixels.Color(0, 0, 0));
pixels.setPixelColor(3, pixels.Color(0, 0, 0));
pixels.setPixelColor(4, pixels.Color(0, 0, 0));
pixels.setPixelColor(5, pixels.Color(0, 0, 0));
pixels.setPixelColor(6, pixels.Color(0, 0, 0));
pixels.setPixelColor(7, pixels.Color(0, 0, 0));
pixels.setPixelColor(8, pixels.Color(0, 0, 0));
pixels.setPixelColor(9, pixels.Color(0, 0, 0));
pixels.setPixelColor(10, pixels.Color(0, 0, 0));
pixels.setPixelColor(11, pixels.Color(0, 0, 0));
pixels.setPixelColor(12, pixels.Color(0, 0, 0));
pixels.setPixelColor(13, pixels.Color(0, 0, 0));
pixels.setPixelColor(14, pixels.Color(0, 0, 0));
pixels.setPixelColor(15, pixels.Color(0, 0, 0));
pixels.show();
pixels.setBrightness(10);
pixels.setPixelColor(0, pixels.Color(255, 255, 0));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(0, pixels.Color(0, 0, 0));
pixels.setPixelColor(1, pixels.Color(255, 0, 255));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(1, pixels.Color(0, 0, 0));
pixels.setPixelColor(2, pixels.Color(0, 0, 255));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(2, pixels.Color(0, 0, 0));
pixels.setPixelColor(3, pixels.Color(0, 255, 255));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(3, pixels.Color(0, 0, 0));
pixels.setPixelColor(4, pixels.Color(255, 255, 255));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(4, pixels.Color(0, 0, 0));
pixels.setPixelColor(5, pixels.Color(255, 55, 35));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(5, pixels.Color(0, 0, 0));
pixels.setPixelColor(6, pixels.Color(35, 90, 255));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(6, pixels.Color(0, 0, 0));
pixels.setPixelColor(7, pixels.Color(155, 255, 55));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(7, pixels.Color(0, 0, 0));
pixels.setPixelColor(8, pixels.Color(25, 195, 66));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(8, pixels.Color(0, 0, 0));
pixels.setPixelColor(9, pixels.Color(10, 225, 75));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(9, pixels.Color(0, 0, 0));
pixels.setPixelColor(10, pixels.Color(45, 15, 255));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(10, pixels.Color(0, 0, 0));
pixels.setPixelColor(11, pixels.Color(25, 35, 45));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(11, pixels.Color(0, 0, 0));
pixels.setPixelColor(12, pixels.Color(155, 210, 45));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(12, pixels.Color(0, 0, 0));
pixels.setPixelColor(13, pixels.Color(255, 35, 125));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(13, pixels.Color(0, 0, 0));
pixels.setPixelColor(14, pixels.Color(200, 35, 135));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(14, pixels.Color(0, 0, 0));
pixels.setPixelColor(15, pixels.Color(255, 255, 155));
pixels.show();
delay(tempo);
pixels.setBrightness(10);
pixels.setPixelColor(15, pixels.Color(0, 0, 0));
pixels.setPixelColor(16, pixels.Color(125, 100, 95));
pixels.show();
if (tempo > 50)
{
  tempo = tempo / 2;
}



}

