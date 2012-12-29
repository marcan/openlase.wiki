### What is JACK and why does OpenLase need it?
Jack is a sound server that allows channeling of realtime audio and MIDI data between applications. Each application that uses the JACK audio server for communications has input and/or output sockets according to if the application needs to send/transmit audio samples.

### How do I configure and run the JACK audio server?
The easiest way to use Jack is via the qjackctl gui. You can install this as follows:

`sudo apt-get install qjackctl`

After installation, launch it

`qjackctl`

The following window will be displayed
![Main qjackctl window](tbd) 

Click on the "Setup..." button. 
* The "Frames/Period" box is the number of "samples" to send per interval. If set too low, you may run out of samples. A value > 512 is a good idea, but will depend on your defined Sample rate.
* The "Sample Rate" box should be set to the "Kpps" rate of your galvos. Typically you can cheat and and use higher values (e.g. with 20kpps galvos you can run 30 or even 48kpps rates, but you will have to shrink the output size of your display.
* In the "Preset Name" box, enter a name for your openlase configuration.
* When done, click the "Save" button and then click the "Ok" button.
![Configuration window](tbd)

Click the start button for the JACK server now:
![qjackctl main window with server started](tbd)