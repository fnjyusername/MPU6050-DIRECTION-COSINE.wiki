RADIANS_TO_DEGREES = 57.2958; 
# RAW ACCELLERATION VALUE AS VECTOR
mpu.getMotion6(&ax, &ay, &az, &gx, &gy, &gz);

Acc_x=ax; 

Acc_y=ax;

Acc_z=ax;

# NORMALIZATION OF VECTOR:
1 = R^2 = ax^2+ay^2+az^2

cos(θx)=ax/R     then   θx=acos(ax/R)

cos(θy)=ay/R     then   θy=acos(ay/R) 

cos(θz)=az/R     then   θz=acos(az/R) 



REAL 3D  TRAJECTECTORY EXAMPLE  BETWEEN X-Y-Z PLANE:	
Say ax=8, ay=10, az=9	

R=√(8^2+ 10^2 + 9^2)= 15.652

cos(θx)=8/15.652 = 0.511;  then θx=acos(0.511)=59.263 ⁰	

cos(θy)=10/15.652= 0.639;  then θy=acos(0.639)=50.291 ⁰
	
cos(θz)=9/15.652 = 0.574;  then θz=acos(0.574)=54.900 ⁰	 

CHECK:  12 = (0.511)2+(0.639)2+(0.574)2



## EXAMPLE VECTOR WITHIN X-Y PLANE:
Say ax=8, ay=10, az=0

R=√(8^2+10^2+ 0^2)= 12.806

cos(θx)=8/12.806 = 0. 625;  θx=acos(0.625)=51.340 ⁰
	
cos(θy)=10/12.806= 0.781;   θy=acos(0.781)=38.659 ⁰

cos(θz)=0/12.806 = 0.000;   θz=acos(0.000)=90.000 ⁰
	
CHECK:  12 = (0.625)2+(0.781)2+(0.000)2
		
## EXAMPLE VECTOR WITHIN Z-Y PLANE:
Say ax=0, ay=10, az=9

R=√(0^2+10^2+9^2)= 13.454

cos(θx)=0/13.454 = 0.000;   θx=acos(0.000)=90.000 ⁰

cos(θy)=10/13.454= 0.743;   θy=acos(0.743)=41.980 ⁰

cos(θz)=9/13.454 = 0.669;   θz=acos(0.669)=48.013 ⁰
	
CHECK:  12 = (0.000)2+(0.743)2+(0.669)2
		
## REAL EXAMPLE VECTOR SENSOR IN LEVELED UPRIGHT POSITION @ REST:
Say ax=0, ay=0, az=1 (az equal to gravitational force reads 16380 in accelerometer)

R=√(0^2+0^2-1^(2 ) )= 1.000

cos(θx)=0/13.454 = 0.000; 
then θx=acos(0.000)=90.000 ⁰
	
cos(θy)=10/13.454= 0.000; 
then θy=acos(0.000)=90.000 ⁰

cos(θz)=1.0/1.000= 1.000; 
then θz=acos(1.000)=00.000 ⁰

CHECK:  12 = (0.000)2+(0.000)2+(1.000)2
