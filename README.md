# LiberNT-Guide
A guide for beginers to LiberNT!


PS: BEFORE DOING THIS, MAKE SURE YOU SELECT WINDOWS 11 AS YOUR DRIVER CHOICE IN THE NVIDIA DRIVER THING!!!

extract your nvidia "game ready" .exe driver into C:\NVDriver using 7-zip

cd C:\NVDriver\Display.Driver
pnputil /add-driver *.inf /install

FIX AUDIO
Go into settings, then go to audio, change your audio device from what it currently is (most likely with HDMI 2 at the end) to the other option
THEN, go to a firefox browser, then play a audio, keep that browser open and then open your app back up, the audio should be there!

ALTERNATIVELY: you can play a mp3 (silent or not) for a few seconds with LiberNT's music player, then pause it, leave that open, then launch your game

FOR BLACK SCREENS ON DXD GAMES!!!

use DXVK for 8-11, and for 12 use vkd3d-proton

Then put the dlls in both the folder right next to your game exe and in your games exe folder /bin if it has one!

AND WHEN REPLACING THE DLLS USING DXVD OR VKD3D-PROTON MAKE SURE TO USE X86/X32!!! IF THAT DOESNT WORK, THEN USE X64!!!

PRO TIP: use lntget install and lntget upgrade to find and download and upgrade packages like SuperTuxKart
PRO TIP #2: go into settings, then mouse, then disable "enchance pointer precision" and turn down your sensativity to something like 8
PRO TIP #3: IF YOU WANT A UNINSTALLER, GEEK UNINSTALLER WORKS ON LIBERNT AS OF RIGHT NOW!!! DOWNLOAD IT OFFICIALLY FROM HERE!!! https://geekuninstaller.com/download
PRO TIP #4: use -novid in steam options so games will load way faster without lag, and wont freeze
PRO TIP #5: in order to manage what executes opon logon, download autoruns from https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns and go to the login/logon tab!
