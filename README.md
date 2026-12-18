<img width="662" height="624" alt="screen" src="https://github.com/user-attachments/assets/273429b7-e207-4d18-941e-b99b4144deb3" />


   

# EdgeTX-Voices Instructions

You'll need to get the following DOS files. 

[ffmpeg.exe](https://www.ffmpeg.org/).  
[wsay.exe](https://github.com/p-groarke/wsay/releases).  

ffmpeg.exe - used to create sound files  
wsay.exe - used to increase the volume of the sound files  

Create a directory on your pc and put all the files in it.
    SoundMaker.exe
    ffmpeg.exe
    wsay.exe
    
The SoundMaker.exe should create any needed folders.

The SDCARD folder will contain the SOUNDS folder that needs to be 
copied to your radio's SOUNDS folder on the SDCARD.

The SoundMaker.exe file reads the .txt files to create the voice files.

    sounds.txt will create fie sounds in SDCARD\SOUNDS\EN
    system.txt will create fie sounds in SDCARD\SOUNDS\EN\SYSTEM
    widgets-flights.txt will create fie sounds in SDCARD\WIDGETS\FLIGHTS
    scripts-inav.txt will create fie sounds in SDCARD\SOUNDS\EN\SCRIPTS\INAV
    
If you add lines to the .txt file the SoundMaker.exe will only create the new wave files.  

Most recent version EdgeTX-Voices-3.0.zip (https://github.com/rhmaddox/EdgeTX-Voices/archive/refs/heads/main.zip)
