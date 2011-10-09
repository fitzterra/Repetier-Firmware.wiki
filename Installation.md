# Installation

## Required software

Go to the [Arduino homepage](http://www.arduino.cc/) and download the latest IDE for your OS.

## Adjustments

The original arduino sources are fine, but have some bad optimizations for serial communication. Look in the boards subdirectory for your board and copy the replacement files into the arduino installation. They are faster versions of the original files, so you don't get any compatibility problems.

## Compile and upload

Start the Arduino-IDE and load the Repetier.pde file.
The IDE will open all other files in that directory, too. Select the file
"Configuration.h" and edit the paramaters, to fit your RepRap and controller. All parameters
are documented in the file, so no further explanation is required. If you are nor sure, read the rest of the docs. They give some deeper explaination, which may help.

Connect your board with your computer and switch the power on. Select the correct COM-Port under Tools->Serial Port and
the correct board under Tools->Board. Click the "Upload" button. After a while
your new firmware should be uploaded and ready to start. If the upload doesn't
start, after the files are compiled, try pressing the reset button on your board once.

## Update from older version

Version 0.32 and 0.35 changed the EEPROM usage, because some parameter aren't 
used any more and new parameter were added. Check the settings before using
the new version. Watch out for new values, tellung you they are 0 - they are 
probably not. Illegal numbers are returned as 0, too.
