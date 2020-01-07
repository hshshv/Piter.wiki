The 'Step' method does not return value.
This is the main method in the Spider class.
Its job is to move the spider: forward, backward or turn.

For example:
mySpider.Step(30, 30, 15);
The firest number is the left-side degrees (premote in 30 degrees).
The seconde number is the left side degrees.
The thired number is the hight of the legs, which tell the spider how much to lift his legs while walking.
you can also write only the 2 first number or only the thired number or even just write 'Step();': in all of this cases the spider will use defulte values for the parameters you didn't write.

In order to step-back, you just write negitive valus such as -30 like so:
mySpider.Step(-30, -30, 15);
Or if you need to step-back, write:
mySpider.Step(false); 
('true' will step him forward, but it will go forward also if you will not write enything, so you dont have to write it).

In order to turn, you just give one positive value and was negitive value to the legs:
mySpider.Step(30, -30, 15); will turn left.
mySpider.Step(-30, 30, 15); will turn right.

Like I said, this is the main method in the Spider class, and you can do almost anything using it, so go crazy.