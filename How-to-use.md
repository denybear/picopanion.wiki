# How to use
* Plug your pico to power (I personally use a mobile phone power bank, so I'm not plugged to any power outlet... it is more portable!)
* plug USB midi cable to your Launchpad and to the USB mini plug of your pico   
* Novation Launchpad Mini is automatically powered from raspberry pico

REST IS TO BE CHANGED

# How does Novation Circuit work?
Novation Circuit groovebox as a strange behaviour when connected to MIDI host (ie. the pico in this case):
* If you press "PLAY/STOP" from the groovebox's keypad, then the groovebox uses its internal clock: in this case, only PREVIOUS and NEXT session switches work on the foot pedal. The other foot switches will have no effect.
* If you press "PLAY/STOP" or "CONTINUE/STOP" from the foot pedal, then the groovebox assumes an external clock to be sent: in this case, all the foot switches should work: PREVIOUS, NEXT, CONTINUE/STOP, PLAY/STOP, TAP TEMPO. In this case however, you need to send external clock signal to groovebox, that is to activate TAP TEMPO functionality. Failing in doing this will cause Novation Circuit not to play any note.   

# What are the functions provided by the foot switches?
Working all the time:
* PREVIOUS: select previous session (previous song) on the Novation Circuit (device will continue to play, BPM will be unchanged)
* NEXT: select next session (next song) on the Novation Circuit (device will continue to play, BPM will be unchanged)   
   

Working only when the TAP TEMPO functionality is ON (ie. pico provides external clock to Novation Circuit):
* PLAY / STOP: Pressing while device is playing stops the playing of the session. Pressing again plays the session from the start of the session.
* CONTINUE / STOP: Pressing while device is playing stops the playing of the session. Pressing again plays the session from the position where the playing previously stopped (ie. continue from previous position).
* TAP TEMPO: Press the switch at least twice so tempo aligns with the press rate (at 1 beat per press). Pressing twice will cause pico to send MIDI clock signals to groovebox, and groveboox will therefore align BPM to the press rate. If you press and hold for more than 2 seconds, then TAP TEMPO functionality is disabled; Novation Circuit groovebox will revert back to its internal clock.   
   

![](https://github.com/denybear/picovation/blob/main/pictures/Picture4.png)


# Demo
Demo video available [on Youtube](https://youtu.be/UQJGs3IX-zY)   
"Performance" video available [on Youtube](https://youtu.be/YmoSgrPomK4) 

