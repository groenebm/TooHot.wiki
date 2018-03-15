Welcome to the TooHot wiki!

![](https://i.imgur.com/uhsY1sM.jpg)

TooHot is a tool for use in sinks and showers to give warning for when the temperature is dangerous level, especially for chidlren or mobility impaired adults. Every year, hundreds die and thousands are injured from water temperature of a dangerous level. 

My project is a usage of the waterproofed version of the DS18B20 sensor chip 

https://www.adafruit.com/product/642?gclid=Cj0KCQjwkKPVBRDtARIsAA2CG6EGnk23ahrxHvcJ4Hm4tKuhivHlrGUDdqvOYBjkad3_N4wJmBZKhC8aAsUJEALw_wcB

and a waterproof LED strip.

https://www.amazon.com/dp/B06XSY4P7P/ref=asc_df_B06XSY4P7P5403541/?tag=hyprod-20&creative=395033&creativeASIN=B06XSY4P7P&linkCode=df0&hvadid=216526532365&hvpos=1o1&hvnetw=g&hvrand=2988874612005599078&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=9015640&hvtargid=pla-349341462699


I have a Pulse width modulation setup for the LEDs, and creating them to work was much easier than I expected. The hardest thing was to do the soldering, and making sure my MOSFETs were set up correctly. I had initially tried to hardwire a 12V outlet into the breadbord, but I learned that the V-out in the Arduino can put out 12V if the input jack is given 12V. 

This is a diagram of my project I made with Fritzing.

![](https://i.imgur.com/oeblqbz.png)

The temperature sensor and the LEDs are united by the arduino, by reading in the temperature (not as easy as it seems, you must do some unit conversions). and then telling the PWM module of the code what to set the three analogwrite to be (between a value of 0 and 256) for each of the LEDs. 


When the water is cold, below 70 degrees, the LEDs are blue. When the water is a comfortable temperature, between 80 and 115 degrees, the led's are gree. Once the temperature gets above 115 degrees, the leds turn red. This is an added value that is immediatly apparent and visible to anyone in the bathroom at the time of the shower. 


Value Added- Being able to chop up and solder the LED light strip was definitly an excercise in value added, and being able to combine a passive led strip and a passive temperature chip into an active sensor- display system is satisfying. 




Code for the OneWire from here: my value added was cleaning it up to be useful for the purposes of temperature detection, it gave WAY too much information all at once. There is some number conversions from Hex to temperature and then to fareheit. 


https://www.pjrc.com/teensy/td_libs_OneWire.html 

Temperature range color matching research is based from this article

https://www.wsj.com/articles/burning-question-what-is-the-best-water-temperature-for-your-bath-or-shower-1451931152





