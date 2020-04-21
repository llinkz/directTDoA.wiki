First note: for best TDoA results, you should always record the entire waveform, the idea is to type the correct frequency in the GUI, depending on the signal waveform, this means that you must type the frequency "center" and choose the right bandwidth accordingly.
![IQ recording spectrogram sample](https://i.imgur.com/e2rBkp4.png)

~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
*** Regular TDoA runs (from 3 to 6 simultaneous KiwiSDR choosed):

1/ Press and hold Left-Mouse button to drag the World Map to the desired location
2/ Enter the FREQUENCY, between 0 and 30000 (kHz)
3/ Choose from the top bar menu a specific bandwidth for the IQ recordings if necessary (default is in config file)
4/ Choose KiwiSDR nodes by Left-Mouse click on and select "Add:" command to add them to the list
5/ You can remove undesired nodes from the list using the "Remove:" command
6/ Hold Right-Mouse button to set the TDoA computed map geographical boundaries
   or select one of the presets from the top bar menu, you can cancel by drawing again by hand
7/ Type some text in the bottom left box to search for a city or TX site to display on final TDoA map (if needed)
8/ Click Start Recording button and wait for some seconds (Recorded IQ files size are displayed in the right window)
9/ Click Start TDoA button and WAIT until the TDoA process stops by itself (it may take some CPU process time!)
10/ Calculated TDoA map is automatically displayed as 'Figure1' ghostscript pop-up window and will close by itself
11/ A PDF file will be created automatically too, it takes time, so wait for the final pop-up window
12/ All TDoA process files (wav/m/pdf) will be automatically saved in a subdirectory of TDoA/iq/

Note: You can re-compute TDoA runs, if you want to exclude nodes, change map boundaries or change known location
      place for example, to do so use the "recompute" script included in each TDoA/iq/ subdirectory. Just modify
	  what you need in the .m file, save and close the editor and octave will start automatically.
	  Don't forget to make the node input(#index) correct, if you modify a 1-4 listing, final should be 1-3


*** UltimateTDoA runs (as much KiwiSDRs as you want):

1/ Check the "ultimateTDoA mode" box and "Favorites only" box if needed
2/ Hold Right-Mouse button to drag a selection box and get a node listing of KiwiSDRs found within the area
3/ Enter the FREQUENCY, between 0 and 30000 (kHz)
4/ Choose from the top bar menu a specific bandwidth for the IQ recordings if necessary (default is in config file)
5/ Click Start Recording button and wait for some seconds (Recorded IQ files size are displayed in the right window)
6/ Click Stop Recording button when you consider file size are enough for TDoA runs (ideally, more than 200KB)
7/ All IQ recordings will be automatically saved in a new subdirectory of TDoA/iq/ and directory window will pop-up
8/ Now use compute_ultimate.py script to run TDoA processes

Note: You can change the map boundaries after step 2, uncheck "ultimateTDoA mode" box, set the map boundaries then
      click the checkbox again before starting the recording process.


*** Sorcerer TCP client feature:

You can choose to start automatically IQ recordings when 2G ALE is detected in Sorcerer software.
1/ In Sorcerer, activate the TCP server in the 2G ALE module using "Start TCP Server (ANSI)" menu
2/ Choose a TCP port of your choice (only private range is allowed in directTDoA, so from 49152 to 65535)
3/ In directTDoA now set the IP and port of the Sorcerer server using the "TCP settings" top bar menu
4/ Also, choose the <duration> of the IQ recordings using the same menu, consider a value of more than 10 seconds

Tune a frequency of your choice in your receiver and adjust the frequency you type in directTDoA accordingly.
Choose between regular or ultimate mode to set more than 3 nodes to record, then click the "sorcerer TCP client" 
checkbox and let the job running alone itself. (checkbox is grayed if no freq typed and less than 3 nodes selected)

When 2G ALE waveform is detected in Sorcerer, directTDoA will automatically start recording on selected nodes  
for your choosed <duration>, in seconds. Then the IQ files will be saved and a file containing (full or partial)
2G ALE IDs and "CALL/CLOSING/SOUNDING" details will be created in same dir in order to keep a trace of what has
been recorded.

Important note: Sorcerer TCP server is only listening to 127.0.0.1, that means you'll be unable to connect to a 
computer running the decoding software from a unix-based remote machine unless you do some network port forwarding.
On the Windows machine i use to host Sorcerer i'm using "trivial_portforward" micro-software to do this stuff.
command line is : "trivial_portforward.exe <outside-port> 127.0.0.1 <sorcerer TCP server port>" 


*** plot_iq.py
This script is included in all subdirectories, it is used to check IQ recording quality by removing
GNSS data from the .wav files, creating a spectrogram of each IQ recordings and putting all in a single PNG file
to run: python plot_iq.py

*** trim_iq.py
This script is also included in all subdirectories, it is used to trim IQ recordings time by removing
undesirable parts of the IQ, with mouse drag and move to select the part you want to keep. This script
is going to save your original IQ files in a IQ subdirectory first, so no worries about experimenting.
Note: if you just close the window, the IQ is left unmodified
      if you just click on the spectrogram view, the IQ will be deleted
      if you select less than 2 seconds, the IQ will also be deleted
to run: python trim_iq.py

*** getmap.py
This script is used to get mapbox files with KiwiSDR nodes and TDoA coordinates locations
usage: ./getmap.py <TDoA-LAT> <TDoA-LON> <known-LAT> <known-LON> <map-style> <filename.pdf>
known bug: maximum 24 mapmarkers are allowed at this time : fixed for IQ recordings < 22
you don't need to run this script manually, it's done automatically on each run and .pdf will be included in
the final TDoA result.