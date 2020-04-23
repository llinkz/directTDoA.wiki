### First Note: for best TDoA results, you should always record the entire waveform, the idea is to enter a different frequency in the GUI, depending on the signal waveform, this means that you must type the frequency "center" of the waveform and choose the right bandwidth accordingly.
## Most of the time: IQ bandwidth 4000Hz and (target frequency + 2 kHz) is OK
![IQ recording spectrogram sample](https://i.imgur.com/e2rBkp4.png)

## Regular TDoA runs (from 3 to 6 simultaneous KiwiSDR):

1. Press and hold Left-Mouse button to drag the World Map to the desired location
2. Enter the FREQUENCY, between 0 and 30000 (kHz)
3. Choose from the top bar menu a specific bandwidth for the IQ recordings if necessary (default is in config file)
4. Choose KiwiSDR nodes by Left-Mouse click on and select "Add:" command to add them to the list
5. You can remove undesired nodes from the list using the "Remove:" command
6. Hold Right-Mouse button to set the TDoA computed map geographical boundaries or select one of the presets from the top bar menu, you can cancel by drawing again by hand
7. Type some text in the bottom left box to search for a city or TX site to display on final TDoA map (if needed)
8. Click Start Recording button and wait for some seconds (Recorded IQ files size are displayed in the right window)
9. Click Start TDoA button and WAIT until the TDoA process stops by itself (it may take some CPU process time!)
10. Calculated TDoA map is automatically displayed as 'Figure1' ghostscript pop-up window and will close by itself
11. A PDF file will be created automatically too, it takes time, so wait for the final pop-up window
12. All TDoA process files (wav/m/pdf) will be automatically saved in a subdirectory of TDoA/iq/

> Note: You can re-compute TDoA runs, if you want to exclude nodes, change map boundaries or change known location place for example, to do so use the "recompute" script included in each TDoA/iq/ subdirectory. Just modify what you need in the .m file, save and close the editor and octave will start automatically. 

> Warning: Don't forget to make the node input(#index) correct, if you are modifying a 1-4 listing, final index should be 1-3


## UltimateTDoA runs (as much KiwiSDRs as you want):

1. Check the "ultimateTDoA mode" box and "Favorites only" box if needed
2. Hold Right-Mouse button to drag a selection box and get a node listing of KiwiSDRs found within the area
3. Enter the FREQUENCY, between 0 and 30000 (kHz)
4. Choose from the top bar menu a specific bandwidth for the IQ recordings if necessary (default is in config file)
5. Click Start Recording button and wait for some seconds (Recorded IQ files size are displayed in the right window)
6. Click Stop Recording button when you consider file size are enough for TDoA runs (ideally, more than 200KB)
7. All IQ recordings will be automatically saved in a new subdirectory of TDoA/iq/ and directory window will pop-up
8. Now use compute_ultimate.py script to run TDoA processes

> Note: You can change the map boundaries after step 2, uncheck "ultimateTDoA mode" box, set the map boundaries then
      click the checkbox again before starting the recording process.


## Sorcerer TCP client feature:

You can choose to start automatically IQ recordings when 2G ALE is detected in Sorcerer software.
1. In Sorcerer, activate the TCP server in the 2G ALE module using "Start TCP Server (ANSI)" menu
2. Choose a TCP port of your choice (only private range is allowed in directTDoA, so from 49152 to 65535)
3. In directTDoA now set the IP and port of the Sorcerer server using the "TCP settings" top bar menu
4. Choose the duration of the IQ recordings using the same menu, consider a value of more than 10 seconds
5. Tune a frequency of your choice in your receiver and adjust the frequency you type in directTDoA accordingly.
6. Choose between regular or ultimate mode to set more than 6 nodes to record, then click the "sorcerer TCP client" checkbox and let the job running alone itself. (checkbox is grayed if no freq typed and less than 3 nodes selected)

When 2G ALE waveform is detected in Sorcerer, directTDoA will automatically start recording on selected nodes for your choosed duration, in seconds. Then the IQ files will be saved and a file containing (full or partial) 2G ALE IDs and "CALL/CLOSING/SOUNDING" details will be created in same dir in order to keep a trace of what has been recorded.

> Important note: Sorcerer TCP server is **only listening to 127.0.0.1**, that means you'll be unable to connect to a remote computer running the decoding software from a **remote machine** unless you do some network port forwarding. On the Windows machine I use to run Sorcerer software here I'm using **trivial_portforward** micro-software to do this stuff.

usage: `trivial_portforward.exe outside-port 127.0.0.1 sorcerer-TCP-server-port` on the machine running Sorcerer

![example of configuration with a directTDoA executed remotely](https://i.imgur.com/e7dpXSh.png)

## plot_iq.py
* Removes GNSS data from the IQ files, create a visual spectrogram of each ones and merge all in a single PDF file

usage: `python plot_iq.py`

## trim_iq.py
* trims IQ recordings by removing undesirable parts in the IQ files. Use mouse click & drag to select the time part you want to keep.

> Note: This script is going to backup your original IQ files in a subdirectory first, so no worries about experimenting.

> If you just **close the window**, the IQ is left **unmodified**, if you just **click once** on the spectrogram view, the IQ will be **deleted** as well as if you select a time period that is **less than 2 seconds**. 

usage: `python trim_iq.py`

## getmap.py
* Get mapbox files with KiwiSDR nodes and TDoA coordinates locations

> You don't need to run this script manually, it's done automatically on each run and .pdf will be included in
the final TDoA result.

> Known bug: maximum 24 mapmarkers on the maps are allowed at this time

usage: `python getmap.py <TDoA-LAT> <TDoA-LON> <known-LAT> <known-LON> <map-style> <filename.pdf>`