Welcome to the starsonify wiki!
StarSonify is an experimental program to convert radio telescope data to sound. Ensure that you have the file called  sky.csv in the same folder as the default.jar file and then hit enter. Use headphones to hear the output because at the time of this writing, the program's output is very soft.
The scheme used for the sonification is as follows.
1. I am using 3d audio to indicate the placement of the bright pixel in space.
2. The frequency maps to height.
3. The volume maps to brightness such that the louder the sound, the brighter the object.
This schema is close to the one used by the [The vOICe](http://www.seeingwithsound.com)
The key difference as far as I understand it is that I am using 3d audio to represent height and not only the frequency to represent height. In addition, I am using a linear scale to map the telescope values to sound and volume values. 
The sky.csv file has the following layout. Be warned, the column headings are not present
Time, right ascension, declination, XL and YR.
The XL and YR values represent brightness that is, the actual values that come from the telescope.
You can use any data you like as long as you keep the layout the same. Call the file sky.csv and you can sonify any data set.