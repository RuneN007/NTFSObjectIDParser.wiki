# Welcome to the NTFSObjectIDParser wiki!

This App requires that you have exported the NTFS $MFT and the $ObjID system file (two of its attributes). Let us assume the NTFS volume starts at sector 32 (use mmls to find the sector to the NTFS partition in your case)

## Export the necessary system files:
Start by exporting the MFT table $MFT, it has always inode number 0. You will need to have sleuthkit installed, and their binaries in your environmental path. You also need a forensic container with the NTFS file system.

`icat -o 32 ForensicContainer.E01 0 > MFT.bin`

The $ObjID file can be found in the $Extent directory (normally inode 11). Use fls to find the inode number, we assume it is 25 in the example below (you should check the inode number of the $ObjID file in your case):

`fls -o 32 ForensicContainer.E01 11`

The command above will list the files in the $Extent directory.

`icat -o 32 ForensicContainer.E01 25-160 > ObjectID-Index-Allocation-Attribute.bin`

If you get an error on the command above, then you either used the wrong inode, or there are only a very few files on the NTFS partition. If the latter is the case, then you can try to export the Index Root Attribute instead:

`icat -o 32 ForensicContainer.E01 25-144 > ObjectID-Index-Root-Attribute.bin`

## Start the NTFSObjectIDParser
Select the MFT.bin file, then the Object-Index-Allocation-Attribute.bin file or the ObjectID-Index-Root-Attribute.bin.

Select timezone UTC or localtime (if not checked). Localtime depends on your computer settings.

## Read the paper
In order to understand the App output, please read the [scientific paper](https://doi.org/10.1016/j.diin.2019.01.013).

## Export output to CSV
It is easier to analyse the output if you export it to CSV and use LibreOffice or Excel for your analysis.
