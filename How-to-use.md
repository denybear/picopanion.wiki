# How to use
* Plug your pico to power (I personally use a mobile phone power bank, so I'm not plugged to any power outlet... it is more portable!)
* plug USB midi cable to your Launchpad and to the USB mini plug of your pico   
* Novation Launchpad Mini is automatically powered from raspberry pico   

# Creating your song
## song excel file
Before actually using picopanion, you need to program it! By "programming", I mean providing the song data so picopanion can play the right chords when required.
Excel file **songs.xls** is here to help you! It contains song data, and by changing the song data, you can instruct picopanion on the notes/chords that should be played. Below is an extract of **songs.xls**. Note you can use any name to name your excel song file:   
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture8.png)

Let's review line by line:
1. First, as you can see in the excel tabs at the bottom of the picture, there is a tab per song. If you want to create a new song, just add a new tab and make sure you name it properly: name of the tab shall start with the song number (between `000` and `063`), then any name as you wish (to help you remember which song it is). The song number is mandatory and helps you loading the song when using picopanion: basically, press/hold the "select song" button, and press the pad corresponding to the song's number. Then release "select song" button and song is loaded. Refer to the below table to understand which pad of the Launchpad corresponds to which song number.   
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture10.png)   

1. Note that the xls array has 6 columns: 4 first rows are audio channels, then pad number, then pad color. Note you can have up to 8 audio channels for a song, and an unlimited number of steps (rows). 
1. Look at first row of excel file: note you can put comments in first cell (ie. in column "A") of any row; just make sure your comment starts with `//` or `!!`, `==`, `#`, `**`...
1. You can also use cell colors to better highlight the song structure.
1. Row 2 lists the instrument used for each audio channel of the song (again: up to 8 audio channels per song); choice is between: `piano`, `piano2`, `reed`, `guitar`, `pluckedguitar`, `bass`, `violin`, `horn`, `oboe`, `clarinette`, `flute`. Each of them have different sound waveforms and ADSR envelopes. You can create for own instruments, see below.
1. Row 4 etc describes a "step" in the song: for each channel, precise the note (from `A0` to `C8`). Next cell corresponds to pad number (in hexadecimal, hence the `0x` prefix): refer to the below table to know each pad number (in hexadecimal again). Last cell corresponds to pad color; only 4 colors are available with my Novation Launchpad: `red`, `yellow`, `amber`, `orange`. Empty cell means no color. You can have `green`, although I don't recommend it as green is used to show "next step in the song".    
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture9.png)   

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
   

# How does picopanion work?
## picopanion functions
There are 3 functions on picopanion, as shown below:   
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture2.png)   

* Select song: press/hold the "select song" button, and press the pad corresponding to the song's number. Then release "select song" button and song is loaded. Refer to the below table to understand which pad of the Launchpad corresponds to which song number.   
![](https://github.com/denybear/picopanion/blob/main/pictures/Picture10.png)   
* Change instrument: pressing one time changes all the song's instrument to the next one. In order: `piano`, `piano2`, `reed`, `guitar`, `pluckedguitar`, `bass`, `violin`, `horn`, `oboe`, `clarinette`, `flute`. So if your song's instrument is bass, pressing first time switches to violin, then a second time switches to horn, etc. From flute, pressing another time switches back to piano. Note that loading the song again resets the instruments to their initial value. Note each instrument has its own waveform and ADSR envelope.
* Reset position: pressing the key brings "green" position indicator back to step 0 in the song.   
   
## Making it work
### Main concepts
* picopanion songs are divided into steps; each step could be a bar, half a bar, or anything you want. Most of the time, a "step" corresponds to a chord change in your song.
* Each step is assigned a to pad (and optionally a pad color) on the lauchpad.
* Pressing any pad (assigned to a step) plays the corresponding step, as defined in the song excel file (could be a chord, a single note, etc). You can press a same pad many times.
* Pressing a pad not assigned to a step plays no sound, and stops currently playing sounds.
* Pad in green is the position indicator, showing the next pad to be pressed in order to follow the song's structure. So if you push the green pad all the time, you play to full song according to the structure that you defined in the song excel file.   

### Using the launchpad
* Press pads as your band plays along. If you know song's structure and chord grid well, you cannot get wrong.
* If your song structure is correct (and the play plays it correct), you end up only pressing the 'green' pad, which always indicates next step in song.

### Using the external optional controller
* I have created an external controller to control picopanion with only 2 fingers: look at [finished product pictures](https://github.com/denybear/picopanion/wiki/Hardware-requirements#finished-product).
* Pressing any of the 2 top keys switches to the next step in the song and plays that step. From there, you can press the same key again to replay the same step, or press the other key to move to and play the next step in the song. Playing the entire song then consists in pressing alternatively one key and the other. 
* Pressing the third key for more than 2 seconds resets the position indicator back to step 0 in the song. That is: it has the same function than the 'reset position' pad on the Launchpad.    

# Demo
Demo video available [on Youtube](https://youtu.be/UQJGs3IX-zY)   
"Performance" video available [on Youtube](https://youtu.be/YmoSgrPomK4) 

