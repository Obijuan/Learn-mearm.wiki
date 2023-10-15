# LOG

## Domingo, 15-Oct-2023

Hace tiempo me compré el robot MeARM de Keystudios. Lo compré por amazon en [este enlace](https://www.amazon.es/gp/product/B08BYMTFCH/ref=ppx_yo_dt_b_search_asin_title?ie=UTF8&psc=1)

Lo monté y lo estuve probando, pero apenas he tenido dedicarle más tiempo. Ahora lo quiero retormar y lo quiero dejar listo para usarlo con FPGAs. Pero lo primero es lograr que funcione bien con el mando que trae

Por alguna razón, está descalibrado y no funciona bien. Voy a hacer pruebas para entenderlo mejor y dejarlo listo

La **documentación** está disponible en [la wiki de Keystudios](https://wiki.keyestudio.com/Ks0198_keyestudio_4DOF_Robot_Mechanical_Arm_Kit_for_Arduino_DIY)  

Leyendo la documentación, he visto que hay que alimentar el robot entre 7 y 15v. Lo he alimentado con la fuente y ha mejorado el movimiento, aunque todavía hay dos ejes que van raros (la pinza y el balancín)

Lo primero será cargar el blinky en la placa compatible arduino que trae. He instalado Arduino 2.2.1. He indicado que tengoun **Arduino UNO** y he cargado el programa del blink. TODO OK!

### Servo de la pinza

Conecto el servo de la pinza a la entrada A0 de la shield. Cargo este programa:

```c
#include <Servo.h>
Servo myservo;  // create servo object to control a servo

void setup()
{
  Serial.begin(9600); 
  delay(1000);
}

void loop() 
{
  myservo.attach(A0);  // modify each pin to adjust 
  myservo.write(0);  // angle value  
  delay(1000);
}
```

