# Welcome to the NTFSObjectIDParser wiki!

This App requires that you have exported the NTFS $MFT and the $ObjID system file. Let us assume the NTFS volume starts at sector 32 (use mmls to find the sector to the NTFS partition in your case)

## Export the necessary system files:
Start by exporting the MFT table $MFT, it has always inode number 0.

`icat -o 32 ForensicContainer.E01 0 > MFT.bin`

The $ObjID file can be found in the $Extent directory (normally inode 11). Use fls to find the inode number, we assume it is 25 in the example below (you should check the inode number of the $ObjID file in your case):

`fls -o 32 ForensicContainer.E01 11`

`icat -o 32 ForensicContainer.E01 25-160 > ObjectID-Index-Allocation-Attribute.bin`

If you get an error on the command above, then you either used the wrong inode, or the there are only a very few files on the NTFS partition. If the latter is the case, then you can try to export the Root Index Attribute instead:

`icat -o 32 ForensicContainer.E01 25-144 > ObjectID-Root-Index-Attribute.bin`

## Start the NTFSObjectIDParser
Selest the MFT.bin file, then the Object-Index-Allocation-Attribute.bin file or the ObjectID-Root-Index-Attribute.bin.

Select timezone UTC or localtime (if not checked). Localtime depends on your computer settings.

## Read the paper
In order to understand the App output, please read the paper which will be published later.

## Export output to CSV
It is easier to analyse the output if you export it to CSV and use LibreOffice or Excel
