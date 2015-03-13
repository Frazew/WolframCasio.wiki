#Plug thoses wires in !
##Voltage
The calculator sends around 4.2V when transmitting data so the the arduino correctly gets it as a high state but the arduino operates at 5V. I first thought it would be a problem but it doesn't appear to be even though it doesn't cost you much to put a resistor or anything to lower that 5V a bit.
##Wires
You might want to take your very good-looking `RS-232` cable and plug the `GND` to the Arduino's `GND`. Then, plug 
your calculator's `Rx` to your arduino's `~10` and the `Tx` to the arduino's `~11`.

#Time to bite some code ! (Got it ?)
If you didn't already do it, it is now time to clone the repository and open the arduino `.ino` file.
##Explanation
The code is actually pretty simple.
####We first declare the wires to which the `Rx` and `Tx` from the calculator are plugged.
    SoftwareSerial calc(10, 11);
####We then initialize both the arduino-to-PC serial and the arduino-to-calculator one. The 9600 is the baud speed.
    Serial.begin(9600);
    calc.begin(9600);
####Then the loop just looks for data available on the PC or the calculator and sends it to the opposite one.
    if(calc.available()) {
        char data = calc.read();
        Serial.write(data);
    }
    if(Serial.available()) calc.write(Serial.read());

###See you on the next page, where we set up the calculator's addin and the computer program