# sub system name: base system(sliding mechanism)
## Fabrication plan: things used
* foam base(30x50)
* servo motor for sliding
* pvc pipe(30 cm)
* aluminium pipe (10mm 12cm)
* aluminum rod(8mm 15cm)
### plan: initially servo motor 886r is fitted on the foam base,and its movement is controlled with the help of audino coding.The pvc pipes are fitted and taking the measurement the aluminium rod and pipes are fitted.
## Interaction aspect details
          Subsystem 2
|     |sub system 1|
|-----|------------|
|Energy interaction| yes  |   
|data interaction| yes |    
|Material interaction|   |   
|spatial interaction|  yes | 

# program:
 #include<servo.h>
 servo servo1;
  int i;
void setup()
{ 
  servo1.attach(9);
serial.begin(9600);
}
int posb=40;
if(posb<160)
posb=posb+10;
else
{ 
  posb= (25);
  servo1.write(posb);
 delay(200);
}
## built sub system photo




 

