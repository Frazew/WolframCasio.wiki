#What are you talking about ?
When you want to transfer a program to another calculator, you put a cable between both ones and hope it will work. This type of cable is a 3-pin cable with the connections `Rx`, `Tx` and of course, ground (`GND`). `Rx` and `Tx` are the two used for actual communication. `Rx` is indeed Receive and `Tx`, Tranfert. (Cable photo)
##How is this useful ?
Well, this type of transmission is `RS-232`, a standard serial protocol used by many devices. It is very basic (sending and receiving bytes in order) yet powerful. I quickly built a small cable from a pair of mini-jack headphones. I guess the best would be to cut the calculator's wire but I wanted to keep it. (Photo)
##I still don't understand the uses
Well, now, we can actually directly plug those wires (`GND`, `Rx` and `Tx`) into the Arduino and use them to send/receive data between both.

###Please see the next page about the Arduino setup
