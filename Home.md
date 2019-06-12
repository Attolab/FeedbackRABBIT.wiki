# Introduction
This program is a graphical user interface (GUI) performing an active stabilization of a pump/probe delay. The error signal (used to compensate the drift of this delay) is extracted from the signal of a ToF spectrometer in a RABBIT setup. The program controls a translation stage via a SmarAct controler, and retrieves data from the Teledyne Lecroy scope.

# How to use the program
When you run the program, this is what you should see:

???Image???

[[FeedbackRABBIT/lapin.png|ALT TEXT]]

The interface is made of three independant tabs. The user will interact with each tab, one after the other, in order to perform the active stabilization.

## Live tab

This tab is used to make sure that we have a correct connection with the instruments and to display the scope signal.

### Scope window

First make sure that the scope is connected to the computer via its USBTMC port. When the scope is on, tick the box int the upper left corner of the window, the label should go to "ON". Select the scope channel displaying the ToF signal. The signal should now be displayed on the right window. 

Note that the program is only able to read informations coming from the scope and displaying them on the screen, it cannot command the scope. Therefore, all settings and adjustements (offset, x and y scales, etc.) are performed on the scope itself. When you are satisfied with the ToF signal, go to the stage window.

### Stage window

This window allows you to interact with the SmarAct controler. When the controler is connected to the computer and switched on, click on the "controler" box and select the adress of the SmarAct device (which should be automatically proposed), and the channel you're interested in. You can now move the translation stage step by step by clicking on the corresponding buttons.

????


### Scan window

????

## Sidebands tab

This tab corresponds to an analysis code retrieving the desired error signal from the scan you just performed.

* Click "Load RABBIT scan" and select any of the .txt files of your RABBIT scan. You should now see your scan in a 2D color-levels representation.

* Click on this graph to select two sidebands in phase quadrature. Each click generates a vertical line corresponding to the edge of a sideband. You can select the sidebands in the order you want, the program will rearrange the edges positions. You have to select two sidebands, they will appear in red, and one band in the background part of the spectrum, in black. If you're not happy with your sidebands, click again and redo the selecting procedure. At the end, what you see on the screen is a representation of the retreived sidebands, from left to right. The signal will be averaged by integrating over the width of each sideband.

* Click "Plot sidebands" to see your two averaged sidebands. A cosine fit is automatically performed. The parameters of the fit should be displayed in the rectangular boxes below the sidebands graph. The phase difference between the two sidebands should be as close as possible to pi/2, which corresponds to phase quadrature.

* Click "Plot error signal" to see the error signal. It should be as linear as possible.


## Feedback tab

This tab allows you to perform active stabilization of the interferometer. The main window displays another view of the ToF signal. The two smaller screens display in live the position of the translation stage and the error over the past 50 seconds. They will be useful to check that the feedback is indeed correct.
