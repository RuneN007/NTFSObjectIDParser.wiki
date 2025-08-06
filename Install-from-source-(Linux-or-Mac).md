# Install NTFSObjectIDParser

This App requires that you have a developer system, and that you have the QT libraries installed.

If you use MacOS, install qt using

`brew install qt`

After unpacking the source below, change the NTFSObjIDParser.pro by commenting out the line #QMAKE_MAC_SDK = macosx13.1


## Download the source
The easy solution is to got to the Code tab in the menu here in Github. Then download the code as a zip file.

`unzip NTFSObjectIDParser-master.zip`

Then go to the directory created during the unzipping.

`cd NTFSObjectIDParser-master`

Run qmake to setup the makefile.

`qmake NTFSObjectIDParser.pro`

Run the make command to compile the source code.

`make`

Now you are finished if you had no errors. A new executable file with the name NTFSObjIDParser should be located in your current directory. You can run the tool by running:

`./NTFSObjIDParser`


