## WIRELESS PHOTO DRIVER
--Zachary McQuigg  
--Wilson Guo  
--Casey Knox  
--Brandon Sidle  


1. [Introduction](https://github.com/zachM94/ECE-387-Group.Final/wiki/Report#introduction)  
2. [Background](https://github.com/zachM94/ECE-387-Group.Final/wiki/Report#background)  
3. [Equipment](https://github.com/zachM94/ECE-387-Group.Final/wiki/Report#equipment)  
4. [Procedure](https://github.com/zachM94/ECE-387-Group.Final/wiki/Report#procedure)  
5. [Code Explanation](https://github.com/zachM94/ECE-387-Group.Final/wiki/Report#code-explanation)  
6. [Results](https://github.com/zachM94/ECE-387-Group.Final/wiki/Report#results)  
7. [Conclusion](https://github.com/zachM94/ECE-387-Group.Final/wiki/Report#conclusion)  
8. [Resources](https://github.com/zachM94/ECE-387-Group.Final/wiki/Report#resources)  



# Introduction  
The motivation for this project is to provide a way to transmit video data wirelessly with an embedded system. The goal is to eliminate the need for a VGA cord which is chunky, and takes up a nice amount of space. So on a smaller scale, we wanted to wirelessly display video and images on a LCD screen the way a VGA cord would for a monitor. To do this, two micro-controllers are used: An Arduino Uno, and an Arduino Mega. One end acts as the transmitter, and the other as a receiver. Both of these microcontrollers are interfaced with RF24 transceivers that send values from one to the other. The transmitter takes video data saved to a SD card and sends it to the receiver, which will then display the video through the TFT LCD touch screen module. Though our original goal was to display video on the LCD; due to hardware constraints (ex. Arduino clock speed) we had to switch from sending video data, to picture data.

# Background
BMP files are organized into at least three sections; bitmap file header, DIB header, and pixel array. The bitmap filer header provides general information about the image file, such as size and address location of pixel array. This section is typically 14 bytes long. Listed below is all the information contained in the bitmap filer header. 
[[Bitmap_file_header.png]]   
[1]  
 The DIB header shares a similar purpose with the bitmap file header except in more detail. Listed below is all the information contained in the DIB header.     
[[DIB_header.png]]  
[2]  
After these two headers, what follows is the pixel array data. Typically the pixel array data is read in sets of three bytes. Each byte corresponds to an R, G and B value.   

# Equipment
* 1x [Arduino Uno](http://www.amazon.com/IEIK-Board-ATmega328P-Cable-Arduino/dp/B00P2FX9WY/ref=sr_1_5?s=electronics&ie=UTF8&qid=1462658554&sr=1-5&keywords=arduino+uno) - $9.99  
* 1x [Arduino Mega](http://www.amazon.com/ATmega2560-16AU-ATMEGA16U2-Arduino-MEGA2560-Duemilanove/dp/B00OH21CRM/ref=sr_1_2?s=electronics&ie=UTF8&qid=1462658613&sr=1-2&keywords=arduino+mega) - $12.99  
* 2x [RF24 Transceiver](http://www.amazon.com/Addicore-nRF24L01-Transceiver-Antistatic-Compatible/dp/B00E594ZX0/ref=sr_1_1?ie=UTF8&qid=1462658439&sr=8-1&keywords=arduino+transceiver) - $6.45  
* 1x [2.8in. 320x240 TFT LCD touchscreen](http://www.amazon.com/SainSmart-Arduino-Mega2560-Raspberry-Display/dp/B00J9AAZNE/ref=sr_1_6?ie=UTF8&qid=1462658278&sr=8-6&keywords=sainsmart+tft+display) - $15.99  
* 6x [Button](http://www.amazon.com/microtivity-IM206-6x6x6mm-Tact-Switch/dp/B004RXKWI6/ref=sr_1_1?s=electronics&ie=UTF8&qid=1462659255&sr=1-1&keywords=arduino+buttons) - 12 pack: $3.92  
* 2x [Breadboard](http://www.amazon.com/Frentaly-MB-102-Point-Prototype-Breadboard/dp/B011SQ3RYU/ref=sr_1_2?s=electronics&ie=UTF8&qid=1462659313&sr=1-2&keywords=breadboard) - 3 pack: $8.97  
* 6x [220 ohm Resistors](http://www.amazon.com/Foxnovo-1120pcs-Resistors-Assorted-1ohm-10Mohm/dp/B00TAVCAMQ/ref=sr_1_4?s=electronics&ie=UTF8&qid=1462659420&sr=1-4&keywords=resistor) - 1120pcs kit: 12.99  
* 1x [SD card reader module](http://www.amazon.com/DIYmall-SD-Card-Module-Arduino/dp/B0116HMH2E/ref=sr_1_2?s=electronics&ie=UTF8&qid=1462659508&sr=1-2&keywords=SD+card+reader+module) - 2 pack: $8.99  
* 1x [4GB SD card](http://www.amazon.com/SanDisk-Memory-Frustration-Free-Packaging--SDSDB-004G-AFFP/dp/B007JRB0RY/ref=sr_1_1?s=electronics&ie=UTF8&qid=1462659587&sr=1-1&keywords=4gb+sd+card) - $6.15  

Total Costs: ~$86.44  
# Procedure
There was a lot of wiring the went into this project, which is why were had to use an Arduino Mega on the receiving end. However, most of the wiring was pretty straight forward, with help from various online resources. In this section of the report we provide pin assignments and diagrams of the various components of this project.

**RF24 Transceiver Pin Assignments:**

**Arduino MEGA:**  
```
CE -> D7   
CSN -> D8   
SCK -> ICSP 3  
MOSI -> ICSP 4   
MISO -> ICSP 1   
IRQ -> Unconnected     
```
**Arduino UNO:**    
```
CE -> D8   
CSN -> D9    
SCK -> ICSP 3    
MOSI -> ICSP 4   
MISO -> ICSP 1  
IRQ -> Unconnected   
```

[[ICSP_header.png]]  


**SD Card Module Pin Assignments:**
```
5V -> 5V  
CS -> D10  
MOSI -> D11  
SCK -> D13  
MISO ->D12  
GND -> GND   
```

**TFT Display Pin Assignments For Arduino Mega:**
```
LED_A -> 5v  
VCC -> 5v  
RD -> 3.3v  
GND -> GND  
DB0-DB7 -> D37-D30  
DB8-DB15 -> D22-D29  
RS -> D38  
WR -> D39  
CS -> D40  
REST -> D41  
```
**Then if you want to implement the SD card reader on the display:**
```
SD_CS -> D53  
SD_DIN -> D51  
SD_CLK -> D52  
SD_D0 -> D50  
```
**Transmitter Diagram:**  
[[Transmitter_fritz.png]]  

**Receiver Diagram (Without TFT Display):**

![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Group.Final/Untitled Sketch 4_bb.png)  

Due to the TFT display having so many pins, presenting a diagram with all those wires would look very chaotic. Due to this, it is a better option to follow the pin assignments that were listed above.
 
**Photo of the Completed Receiver:**  
![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Group.Final/Receiver.jpg)  


**Photo of the Completed Transmitter:**  
![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Group.Final/Transmitter.jpg)  
 
# Code Explanation

**Button Press Algorithm:**

    void loop() {
    
      buttonState7 = digitalRead(buttonPin7);
      buttonState6 = digitalRead(buttonPin6);
      buttonState5 = digitalRead(buttonPin5);
      buttonState4 = digitalRead(buttonPin4); 
      buttonState3 = digitalRead(buttonPin3);
      buttonState2 = digitalRead(buttonPin2);
    
      //*********Print Picture 1*********
      if (buttonState7 == LOW){
        pressed7 = 1;
      }
      else if (buttonState7 == HIGH){
        if (pressed7 == 1) {
          RGB.state = 1;
          if (!radio.write( &RGB, sizeof(RGB) )){
            Serial.println(F("failed"));
          }
      
          readPic("pic1.bmp");
          pressed7 = 0;
        }
      }
      //*********************************
    
      //*********Print Picture 2*********
      if (buttonState6 == LOW){
        pressed6 = 1;
      }
      else if (buttonState6 == HIGH){
        if (pressed6 == 1) {
          RGB.state = 1;
          if (!radio.write( &RGB, sizeof(RGB) )){
            Serial.println(F("failed"));
          }
      
          readPic("pic2.bmp");
          pressed6 = 0;
        }
      }
      //*********************************
    
      //*********Print Picture 3*********
      if (buttonState5 == LOW){
        pressed5 = 1;
      }
      else if (buttonState5 == HIGH){
        if (pressed5 == 1) {
          RGB.state = 1;
          if (!radio.write( &RGB, sizeof(RGB) )){
            Serial.println(F("failed"));
          }
      
          readPic("pic3.bmp");
          pressed5 = 0;
        }
      }
      //*********************************

      //*********Print Picture 4*********
      if (buttonState4 == LOW){
        pressed4 = 1;
      }
      else if (buttonState4 == HIGH){
        if (pressed4 == 1) {
          RGB.state = 1;
          if (!radio.write( &RGB, sizeof(RGB) )){
            Serial.println(F("failed"));
          }
      
          readPic("pic4.bmp");
          pressed4 = 0;
        }
      } 
      //*********************************
    }

When designing the button press algorithm, we knew we would have to find a way to send a signal to the receiving end to tell the microcontroller that a button has been pressed and it is time to print. We did this by creating a RGB.state function and adding it to the struct of RGB values. How this works is when a button is pressed, the RGB.state is set to one and sent to the receiving end. At the end of the picture printing process, the RGB state is set back to 0 and the TFT display keeps the picture displayed on the screen until a new button is pressed. This method works very well and gives the ability to print multiple photos to the screen.

**Picture Decomposing Algorithm:**

    void readPic(String picName){
  
      delay(200);
      myPic = SD.open(picName);

      for(int x = 0; x < 14; x++){
        myPic.read();
      }    
  
      DIBSize = myPic.read();

      for(int j = 0; j < (DIBSize-1); j++ ){
        myPic.read();
      }
  
      count = 0;
  
      while (count != 76800){
        RGB.R = myPic.read();
        RGB.G = myPic.read();
        RGB.B = myPic.read();
        count++;
        if (!radio.write( &RGB, sizeof(RGB) )){
          Serial.println(F("failed"));
        }
      }
      myPic.close();
    
      RGB.B = 0;
      RGB.R = 0;
      RGB.G = 0;
      RGB.state = 0;
      if (!radio.write( &startPrint, sizeof(unsigned long) )){
        Serial.println(F("failed"));
      }
    }

The delay in the beginning of the code is used to synchronize the transmitter and receiver. Without it, the pictures displayed on the receiver's side would be shifted. Next, the code opens the picture file and starts reading the bitmap file header and DIB header with the use of for loops. Information in the header files is not particularly useful for this project. Once the code gets past the two loops it will encounter the pixel array data. Here, a while loop is used to harvest a set of three bytes at a time. Once these three bytes are acquired it will send them to the receiver. This will repeat until all the pixel data is harvested and sent to the receiver.  

**Print to Screen Algorithm:**

    void loop() {     
        if ( radio.available()){
                              
          while (radio.available()) {                    
            if(RGB.state == 0 && RGB.R == 0 && RGB.G == 0 && RGB.B == 0){
              radio.read( &RGB, sizeof(RGB));  
              myGLCD.fillScr(0, 0, 0);
              x = 0;
              y = 0;
         
            }
            else{
            radio.read( &RGB, sizeof(RGB));  
            onetotone = 1;
            }
          }
      
          if (x == 320){
            y++;
            x = 0;
          }
      
          myGLCD.setColor(RGB.R, RGB.G, RGB.B);
          myGLCD.drawPixel(x, y);
      
          if (y > 240){
            y = 0;
            x = 0;
            RGB.state = 0;
          }
          if (onetotone == 1){
            x++;
          }
          onetotone = 0;
       }
     
    
    }

There were a lot of problems that arose during the creating of the print screen algorithm. Initially we thought to send the data from the transmitting SD card and save the data to the receiving SD card. This idea was quickly thrown out when we realized how slow the printing process would be. If the TFT display on the receiving end had to read every pixel value from an SD card before printing to the screen, then the time required to print would take too long, so we decided to try and not use the SD card attached to the TFT display. We then tried to transmit the picture data over and save the RGB values within an array. This, however, was an impossible task when using an Arduino Mega because it has a very small amount of memory. The TFT display is 320x240 pixels, meaning that the array would have to hold data for 76800 pixels. This array was simply too big and took up to much memory on the Arduino. Therefore, we designed an algorithm to print the picture in live time by printing each pixel instantly as it was transmitted over. What this means is, after reading the RGB value from the picture on the transmitting end and sending it over, we instantly displayed that single pixel on the screen. After each pixel was printed, we updated our x and y coordinates in preparation for the next pixel. This method was very time consuming. The initial time to print the photo to the screen turned out to be about one minute and 15 seconds, but by optimizing the code we were able to get this time down to about 50 seconds. The reason we had to go with this method for the final version of the code was because it was the only way we found to print a full screen image using an Arduino Mega.

# Results

Picture of the Final Working Product:
![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Group.Final/Completed Project.jpg) 
 The system can display up to four images stored on an SD card, and they may be selected using the four push buttons. Two more buttons were wired up to allow for two more pictures to be printed if one would wish to do so. The system can easily be modified to display more images either by increasing the amount of buttons, or making next and previous image buttons.

These are the Four pictures Printed to the TFT Display:
![](https://raw.githubusercontent.com/wiki/zachM94/ECE-387-Group.Final/pictures.jpg) 

The SD card reader can read any size SD card, which must be formatted in FAT32. The system can display .bmp files, which take about 50 seconds each to render. The effective distance between wireless transceivers is about 40 feet in clear conditions, so the transmitter and receiver would not have a problem being placed in separate rooms.
# Conclusion  
Overall, our final product does not reflect exactly what we proposed. Originally we intended to make a wireless video driver, but due to the constraint of a slow clock speed on Arduino boards, we moved to still pictures instead of video. However, if we look at our results from a technical perspective, we have achieved a primitive form of a video driver. A single frame on a video is just a single picture. To bridge the gap between a picture driver and video driver it mostly comes down to one thing, speed. To achieve our original goal, we should proceed by moving to a much faster micro-controller. Then, we have to convert the libraries and drivers that we are currently using to work with the new micro-controller if none are available. Next, we can start looking into the data structure of a video file. By integrating these together we can create a wireless video driver.   

# Resources   
"Arduino Driver for NRF24L01 2.4GHz Wireless Transceiver." Github.com. Web. 25 Feb. 2016  
<https://github.com/maniacbug/RF24>.

"Arduino SD Card Example." _Getmicros.net_. Web. 28 Feb. 2016.  
<http://www.getmicros.net/arduino-sd-card-example.php>

"BMP File Format." Wikipedia.org. Web. 10 Apr. 2016.  
<https://en.wikipedia.org/wiki/BMP_file_format>.

"Library: UTFT." Rinkydinkelectronics.com. Web. 6 Apr. 2016.  
<http://www.rinkydinkelectronics.com/library.php?id=51>.
