Arduino LED Yakma (Temel);
Bu projede Arduino kullanarak tek bir LED’in dijital pin üzerinden yakılması gösterilmektedir.
Arduino’ya yeni başlayanlar için temel bir örnektir.

Proje Amacı;
Arduino dijital çıkış pinlerinin kullanımını öğrenmek
LED gibi basit elektronik bileşenlerin kontrolünü kavramak
Gömülü sistemlere giriş yapmak

Devre Bağlantısı;
Bileşen	Arduino
LED uzun bacak (+)	Dijital Pin (örn. 13)
LED kısa bacak (–)	GND (220Ω direnç üzerinden)

LED’in yanmaması veya zarar görmemesi için direnç kullanılması gerekir.

Kodun Çalışma Mantığı;
LED bağlı olan pin OUTPUT olarak ayarlanır
Pin HIGH yapıldığında LED yanar
Pin LOW yapıldığında LED söner
Bu işlem loop() fonksiyonu içinde sürekli tekrar eder

//ENGLISH

Arduino LED Control (Basic);
This project demonstrates turning on a single LED using an Arduino digital pin.
It is a basic example for beginners who are new to Arduino.

Project Purpose;
Learn how to use Arduino digital output pins
Understand how to control simple electronic components such as LEDs,
Get an introduction to embedded systems

Circuit Connections;
Component	Arduino
LED long leg (+)	Digital Pin (e.g. 13)
LED short leg (–)	GND (through 220Ω resistor)

A resistor is required to prevent the LED from being damaged.

How the Code Works;
The pin connected to the LED is set as OUTPUT,
When the pin is set to HIGH, the LED turns ON
When the pin is set to LOW, the LED turns OFF
This process continuously repeats inside the loop() function

