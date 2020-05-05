.1 Skoðaðu Vélbúnaður og blink: Ladyada´s lesson 0, 1 og 2 og svaraðu eftirfarandi spurningum: (4%)

  1 það er 5volt og 3volt "regulator" nokkrir resistorar myndi skjóta á að þetta sé eitthverskonar öryggi þannig að brettið deyr ekki bara útaf maður gerði eitthvað vitlaust 

  2 pinni 13 er tengdur beint við led ljósið á brettinu

  3 digital pinnar taka bara tvo gildi HIGH og LOW en analog er með eins og þú vilt gildi eins og T.D stýri pinni eða potentiometer

  4 pwm er notað til að T.D stjórna birtu frá led eða hraða á mótor og gerir það með því að breyta digital yfir í analog

.2 Pushbutton (Digital Input) í TinkerCad Projects (4%)

  1 það skiptir ekki máli

  2 einga hugmynd en pinni 2 verður að vera stilltur á "LOW"

  3 breytta pinna 2 í LOW

.3 Potentiometer (Analog Input) í TinkerCad Projects (4%)

  1 breytir analog yfir í digital td með því að taka hljóð úr míkrafóni og breytir þeim skilaboðum í gildi það gerir það með því að reikna spennu og straum og breytir því í gildi. adc gerir ráð fyrir því að 5v verður að gildi 1023 t.d
  
  2 

.4 Using the Serial Monitor í TinkerCad Projects (4%)

  1 9600 bits á sekúntu ef þú breytir því þá hækkar það bara td Serial.begin(57600) þá eru það 57600 bits á skúntu "Serial.begin er notað til að stilla samskiptahraða, í bits per second"

.5 Photoresistor (Analog Input) í TinkerCad Projects (4%)

 1 útaf því að 0-255 er bara fyrir 8 bit PWM timer (analogWrite) sem er notað á arduino. 0-1023 er fyrir 10 bit analogRead

.6 Ultrasonic Distance Sensor í TinkerCad Projects (5%)

  1// inches = microsecondsToInches(duration);
  cm = microsecondsToCentimeters(duration);

  //Serial.print(inches);
  //Serial.print("in, ");
  Serial.print(cm);
  Serial.print("cm");
  Serial.println();1. 

  2 t.d ef gildið er HIGH pulsln() bíður eftir að pin fer frá LOW yfir í HIGH startar timing bíður svo eftir að pin verður LOW aftur og stoppar timing skilar svo lengd púlsins í microsekúntum eða gefst upp og skilar 0. timeout er fjöldi microsekúntna sem það tekur fyrir púlsin til að byrja default er 1 sekúnta

.7 Project 6: Light Theremin (hátalari og ljósviðnám) í TinkerCad Projects (5%)

  1 er  brot  af  einu "period" sem "sgnal" eða kerfi er virkt.
    formúla D=pw x 100%    D=duty cycle pw="pulse width" T= is the total period of the signal.
              T

  2 hertz er fjöldi bylgja sem fara frammhjá á sekúntu

allar tengingar og tinkercad teikningar(átti erfitt með að láta github spila video svo setti bara link að youtube þar sem ég uploadaði)

[pushbutton](https://youtu.be/9nxgZyxMfE8)

[pushbutton tinkercad](https://youtu.be/jKGCKxP1I8o)

[Ultrasonic Distance Sensor](https://youtu.be/MsPCUHsNUpE)

[Potentiometer](https://youtu.be/P4w1nvf3Td8)

[Potentiometer tinkkercad](https://youtu.be/V5rsdQC6aYg)

[Light Theremin og Photoresistor](https://youtu.be/kWrQDaAKWzA)

![light thermin og photoresistor tinkercad](https://github.com/nephrox/vesm1/blob/master/lokaverkefni/light.png)

