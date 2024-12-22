# Systems and Wiring Diagram

![D-O Systems Diagram](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-O%20System%20Diagram.png)

## Cable connections and colors

**Mot1**
```
Wire#   MKR Wifi Pin    Code define        Wire color      Motor connection
1	VCC				—> Blue		—> Pololu L VCC
2	GND				—> Green	—> Pololu L GND
3	PinA1/D16(I)	MOT1_ENCA	—> Yellow	—> Pololu L ENCA
4	PinA2/D17(I)	MOT1_ENCB	—> White	—> Pololu L ENCB
5	PinA0/D15	MOT1_EN		—> White	—> DRV8871 L GND (pull low)
6	PinA3/D18~	MOT1_PWMA	—> Red		—> DRV8871 L IN1
7	PinA4/D19~	MOT1_PWMB	—> Black	—> DRV8871 L IN2
```

**Mot2**
```
Wire#   MKR Wifi Pin    Code define        Wire color      Motor connection
1	VCC				—> Blue		—> Pololu R VCC
2	GND				—> Green	—> Pololu R GND
3	PinD7~(I)	MOT2_ENCA	—> Yellow	—> Pololu R ENCA
4	PinD6~(I)	MOT2_ENCB	—> White	—> Pololu L ENCB
5	PinA5/D20	MOT2_EN		—> White 	—> DRV8871 R GND (pull low)
6	PinD2~		MOT2_PWMA	—> Red 		—> DRV8871 R IN1
7	PinD3~		MOT2_PWMB	—> Black	—> DRV8871 R IN2
```

**10-Pin Neck Connector**

![Flachkabelanschluss](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-O%20Neck%20Connector.jpg)

```
Neck conn pin   Goes to
Pin 1		STEMMA GND (Black) / Dynamixel GND (Black)
Pin 2		STEMMA V+ (Red)
Pin 3		STEMMA SDA (Blue)
Pin 4		STEMMA SCL (Yellow)
Pin 5		Dynamixel TTL 
Pin 6		Dynamixel VCC
Pin 7-10	Unused (Neopixel?)
```

**Amplifier and Speakers**

D-Ov2Evo uses a [dual 15W amp based on the TPA3110D2 amplifier chip](https://www.ebay.de/itm/375607540846?chn=ps&_ul=DE&_trkparms=ispr%3D1&amdata=enc%3A1529BfEMQRyKMHJyStuJWiw29&norover=1&mkevt=1&mkrid=707-134425-41852-0&mkcid=2&mkscid=101&itemid=375607540846&targetid=2381626844604&device=c&mktype=pla&googleloc=9042583&poi=&campaignid=21674357977&mkgroupid=167855164998&rlsatarget=pla-2381626844604&abcId=10011854&merchantid=5361933400&gad_source=1&gbraid=0AAAAAD_G4xYglry8tOLoRzYDoNKy9M3M0&gclid=Cj0KCQjwi5q3BhCiARIsAJCfuZkzm3pXPPpAXISa7Y4wAMQvCEdvr34sfPE2GqFMjwEqPDUyu37EyrYaAg1oEALw_wcB) and [CQRobot 5W 8Ohm speakers](https://www.cqrobot.com/index.php?route=product/product&product_id=1467&search=speaker&description=true). Please connect as follows:

![Amp Connections](https://github.com/bjoerngiesler/BBDroids/blob/main/Documentation/D-O/D-O%20Amp%20Connections.jpg?raw=true)

* Loudspeakers get connected to the two output pin pairs
* VCC/GND gets connected to the main power supply board using a XT30 cable
* On the 3-prong input connector (L/GND/R), the GND pin is not strictly needed since we already have GND through the supply board, but it helps reduce noise. If you want to connect it, it goes to pin 2 of the 5-pin amp connector as shown in the image.
* The L and R of the input connector go to either the top or bottom two pins of the speaker connector.

