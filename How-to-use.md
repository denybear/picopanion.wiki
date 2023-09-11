# How to use
* Plug your pico to power (I personally use a mobile phone power bank, so I'm not plugged to any power outlet... it is more portable!)
* plug USB midi cable to your Launchpad and to the USB mini plug of your pico   
* Novation Launchpad Mini is automatically powered from raspberry pico   

# Creating your song
## song excel file
Before actually using picopanion, you need to program it! By "programming", I mean providing the song data so picopanion can play the right chords when required.
Excel file **songs.xls** is here to help you! It contains song data, and by changing the song data, you can instruct picopanion on the notes/chords that should be played. Below is an extract of **songs.xls**. Note you can use any name to name your excel song file:   
![](https://github.com/denybear/picovation/blob/main/pictures/Picture4.png)

Let's review line by line:
1. First, as you can see in the excel tabs at the bottom of the picture, you have a tab per song. If you want to create a new song, just add a new tab and make sure you name it properly: name of the tab shall start with the song number (between `000` and `063`), then any name as you wish (to help you remember which song it is). The song number is mandatory and will help you loading the song when using picopanion: basically, you press/hold the "select song" button, and press the pad corresponding to the song's number. then release "select song" button and song is loaded. Refer to the below table to understand which pad of the Launchpad corresponds to which song number.   
![](https://github.com/denybear/picovation/blob/main/pictures/Picture4.png)   

1. Note that the xls array has 6 columns: 4 first rows are audio channels, then pad number, then pad color. Note you can have up to 8 audio channels for a song, and an unlimited number of steps (rows). 
1. Look at first row of excel file: note you can put comments in first cell (ie. in column "A") of any row; just make sure your comment starts with `//` or `!!`, `==`, `#`, `**`...
1. You can also use cell colors to better highlight the song structure.
1. Row 2 lists the instrument used for each audio channel of the song (again: up to 8 audio channels per song); choice is between: `piano`, `piano2`, `reed`, `guitar`, `pluckedguitar`, `bass`, `violin`, `horn`, `oboe`, `clarinette`, `flute`. Each of them have different sound waveforms and ADSR envelopes. You can create for own instruments, see below.
1. Row 4 etc describes a "step" in the song: for each channel, precise the note (from `A0` to `C8`). Next cell corresponds to pad number (in hexadecimal, hence the `0x` prefix): refer to the below table to know each pad number (in hexadecimal again). Last cell corresponds to pad color; only 4 colors are available with my Novation Launchpad: `red`, `yellow`, `amber`, `orange`. Empty cell means no color. You can have `green`, although I don't recommend it as green is used to show "next step in the song".    
![](https://github.com/denybear/picovation/blob/main/pictures/Picture4.png)   

## Processing your song
Once you have created your excel song file, you need to "process" it so it can be used by picopanion. This is done in 2 steps:   
### songxls.py python script 
You shall use songxls.py python script as first step. Put songxls.py and your song excel file in the same directory, then do:   
```
cd {directory name}
python songxls.py {name_of_your_song_file.xls}
```   
Output of the file is a `song.h` file that shall be compiled to form a new picopanion executable file.   
Make sure you copy `song.h` to the source directory of picopanion so it is build properly!   

### building picopanion executable 
Make sure you copy the new `song.h` to the source directory of picopanion so it is build properly!   
Refer to [How to build](https://github.com/denybear/picopanion/wiki/How-to-build) section of the wiki to know how to build picopanion executable; then, load it in your raspberry pico and you should be able to hear your song!   

# Creating more sounds
Explore the `waveforms` folder. You have basically 2 different ways to design a new instrument, as listed below.   
1. ONDES256.py generates a waveform according to harmonics. You can define the type of wave form (sinus, triangle, saw1 and saw 2, square), as well level of harmonics, amplitude and phase. Explore the sourcecode to better understand.
1. SVG256.py generates a waveform from a SVG drawing. Use `piano.svg` as an example, or you can start drawing your own waveform from `empty.svg`. Explore the sourcecode to better understand.   

For these 2 programs, output is a `.csv` file that can be pasted to `synth.cpp` to create a new instrument; however `synth.cpp` shall also be modified to take this new instrument into account.   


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

