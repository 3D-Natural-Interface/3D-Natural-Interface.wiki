
![](https://raw.githubusercontent.com/3D-Natural-Interface/3D-Natural-Interface/master/wiki/software.png)
### A software structure
The proposed system can be divided into four parts as hand motion recognition, communication with mobile device, object control and graphic rendering. 
1) The communication part with the mobile device connects the mobile device with the PC through the cloud server and delivers the built-in IMU sensor values ​​of the mobile device to the PC. 
2) The hand motion recognition section processes the raw hand data received through the lip motion and recognizes what kind of hand operation the current user has taken. 
3) If input is received as part of the mobile device, calculate the slope and degree of rotation of the current mobile device using the IMU value received from the PC. Also, if input is received from the object control to the hand recognition section, it calculates how the object should change according to the recognized hand movements.
4) In the graphic rendering part, the image is transformed through the value calculated in the 3D object control part.