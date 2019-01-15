Latex Paper Template: https://www.ieee.org/conferences/publishing/templates.html

ToDo:

State of the Art?
* als Referenz [1] bsp. Die LED-Box85[1]
* Firmenname, Produktname&Version, Jahreszahl(erscheinungsdatum)
* ca 3 vergleichbare Produkte und erwähnen, was der unterschied dazu ist.

Wie I2C ?
* nur erwähnen, als gegeben vorraussetzen

Alte Matrix auch nur erwähnen, dass nicht funktioniert, angabe, warum nicht fkt. und jetzt neue Hardware verwendet.
* kommt sowohl in Kapitel 3 als auch in Fazit kurz rein

was für References?
* Datenblatt? (wenns was bringt)
* Vergleichsprodukte aus state of the art

Kapitel 3 aus: http://ceur-ws.org/Vol-1812/JARCA16-paper-3.pdf
	sind dann so sachen, wie was haben wir gemacht.


State of the Art.

In this chapter we name three diffrent Products with similar behavior as our Matrix.

First of all there is the TEBE \ref{ledtebe}, this Matrix has only one row for letters wich can be infinite long. Our Matrix got only one row too, but the length is limited by 16 LEDs.
In contrast to our Matrix, there is the possibility to use multiple Color for the LEDs, colored text can be shown if needed, but no support for colored images is avaliable. To print some Letters on the TEBE Matrix, you need to use a windows application and set your text. Special characters like Stars are supported, but no image can be shown. Compared with our Matrix we just need a Smartphone to change the currently displaying message. So the TEBE is more suitable for static outputs, wich have only to be changed a few times a day. There is a timemanaging system, were you can define, how often your message should change, but you need to know this message at initialisation time. Therefore this module can be used inside and outside. Our Matrix is just suitable for dry environments. An extension to the TEBE Matrix is the Proline \ref{ledproline}. This serie supports multiple lines above, in theory there is no limitation for the number of rows to be used. But there is still no imagesupport as in our Matrix avaliable. It is possible to Print out different Characters on different rows with individual color, so you could try to do some ASCII-Arts but no real image can be shown.

Another comparable product is the Eurolite ESN \ref{esn}. There is also just one row of Characters possible. Therefore each Pixel can be shown in different color. The output can be displayed in 14 different fonts, is able to blink if necessary and can move to any direction. Out Matrix just supports one direction and only one font with capital Letters and some special characters. Another nice Feature is that the current time can be displayed in different styles (DD.MM.YYYY, US/UK or MM.DD.YYYY). This feature could be implemented to our matrix in future work. Even though there is the possibility to color each LED separately, there is still no image support avaliable.


@misc{ledtebe, author = "ACT GmbH", title = "Laufschrift Serie TEBE"}
@misc{ledproline, author = "ACT GmbH", title = "Laufschrift Serie Proline"}
@misc{esn, author = "eurolite" ,  title = "ESN 7x80 5mm LED-Laufschrift"}

@misc{ledlibrary,
  title = {{Adafruit Python LED Backpack}},
  note  = "\url{https://github.com/adafruit/Adafruit_Python_LED_Backpack}",
}