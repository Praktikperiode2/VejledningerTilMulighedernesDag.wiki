## Opgave: Tænd og sluk en LED med en trykknap 

>1. Opsætning af Arduino: 
>    * Tilslut din Arduino til computeren via USB. 
>    * Åbn Arduino IDE (Integrated Development Environment). 
>    *  Vælg den korrekte Arduino-model og port under “Værktøjer” > “Board” og “Port”. 
>2. Hardwareopsætning:
>    * Forbind en LED til pin 13 (anvend en modstand for at undgå skade på LED’en).
>    * Forbind en trykknap til en anden pin (f.eks. pin 2). 
>3. Variabler og kontrolstrukturer: 
>    * Definér en variabel for LED-pinden: int ledPin = 13; 
>    * Definér en variabel for trykknap-pinden: int buttonPin = 2; 
> ## Starte Koden: 
>~~~c
>void setup() 
>{
>  pinMode(ledPin, OUTPUT); // Sæt LED-pinden som output 
>
>  pinMode(buttonPin, INPUT_PULLUP); // Sæt trykknap-pinden som input med pull-up modstand
>} 
>
>void loop() 
>{ 
>    int buttonState = digitalRead(buttonPin); // Læs trykknap-tilstanden  
>
>    if (buttonState == LOW) // Hvis knappen er trykket ned 
>    { 
>        digitalWrite(ledPin, HIGH); // Tænd LED'en
>        delay(1500);
>    } 
>    else 
>    { 
>        digitalWrite(ledPin, LOW); // Sluk LED'en 
>    } 
>} 
>~~~

_**Når opgaven er løst, huske at lægge startekoden på Arduinoen igen, inden næste kunde afprøver en løsning.**_



## Løsningsforslag

>~~~c
>int ledPin = 13;
>int buttonPin = 2;
>
>void setup() 
>{
>  pinMode(ledPin, OUTPUT); // Sæt LED-pinden som output 
>
>  pinMode(buttonPin, INPUT_PULLUP); // Sæt trykknap-pinden som input med pull-up modstand
>} 
>
>void loop() 
>{ 
>    int buttonState = digitalRead(buttonPin); // Læs trykknap-tilstanden  
>
>    if (buttonState == LOW) // Hvis knappen er trykket ned 
>    { 
>        digitalWrite(ledPin, HIGH); // Tænd LED'en 
>        delay(1500);
>    } 
>    else 
>    { 
>        digitalWrite(ledPin, LOW); // Sluk LED'en 
>    } 
>} 
