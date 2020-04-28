1
  1
  2 pinni 13 er tengdur beint við led ljósið á brettinu
  3 digital pinnar taka bara tvo "value" HIGH og LOW en analog er með hvað sem þú villt "value" eins og T.D stýri pinni eða potentiometer
  4 pwm er notað til að T.D stjórna birtu frá led eða hraða á mótor og gerir það með því að breyta digital yfir í analog
2
  1 það skiptir ekki máli
  2 einga hugmynd en pinni 2 verður að vera stilltur á "LOW"
  3 breytta pinna 2 í LOW
3
  1
  2
4
  1 9600 bits á sekúntu ef þú breytir því þá hækkar það bara td Serial.begin(57600) þá eru það 57600 bits á skúntu "Serial.begin er notað til að stilla samskiptahraða, í bits per second"
5
 1 útaf því að 0-255 er bara fyrir 8 bit PWM timer (analogWrite) sem er notað á arduino. 0-1023 er fyrir 10 bit analogRead
6
  1
  2
7
  1
  2