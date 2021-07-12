# Motor Sizing

|Sl.no| Components | Mass | Area | Volume |
|-----|------------|------|------|--------|
|1|Slider| 294.83 grams | 68 square inches | 18 cubic inches|
|2|Wiper blade| 715.315 grams | 142.25 square inches|36.75 cubic inches|

Total mass of the components (m) = 1010.145 grams
                                 
                                   = 1.01 kg

Force exerted by the components (F) = m*g
                                    
                                    = 9.898 N
  
Torque (T) = m*r
 
            = 1.01 kg * 1.27 cm

           = 1.28 kg-cm

A DC motor with torque 2 kg-cm and 60 rpm is required.


# Battery sizing

|Sl.no| Components | Quantity | Voltage | Current |
|-----|------------|----------|---------|---------|
|1| DC motor| 1 |12 V| 300 mA |
|2| Ultrasonic sensor |2|5 V| 80mA|
|3| IR sensor | 1 | 5 V | 40 mA |
|4| Arduino Uno | 1 | 5 V | 100 mA |
|5| LED light | 1 | 1.5 V | 5 mA |

### Factor of Safety = 1.2

### Power requirement including FOS
 1) 12 V - 360 mA
 2) 5 V - 270mA

 Battery runtime = 3 hrs

## Battery specifications
 
1) 12 V - 1.08 Ah
2) 5 V - 0.81 Ah 

