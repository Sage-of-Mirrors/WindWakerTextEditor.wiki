**BMC**, likely short for **B**inary **M**essage **C**olor, is a file format that contains a bank of colors. These colors are used by the color control codes to change the text's color. There may be other versions of the BMC format, like there are other versions of the [BMG](https://github.com/Sage-of-Mirrors/WPFTextEditor/wiki/BMG-(Message-Bank)) format. The version documented here is the one found in *The Legend of Zelda: The Wind Waker*.

## Header
The header of the BMC file is simple, consisting of a MAGIC string, the file size, and an unknown value. Structures are padded to 32/0x20 bytes in length, so although the header is 32/0x20 bytes long, only 16/0x10 bytes contain actual data.
````
// 32/0x20 bytes long
/*0x00*/ const string MAGIC = "MGCLbmc1";

/*0x08*/ int FileSize;

/*0x0C*/ int UnknownField2; // Value of 1 in TWW

// The remaining 16/0x10 bytes are padding
````

## CLT1
CLT1 (which likely means **C**o**L**or **T**able) contains a list of colors preceded by a header.

### Header
The CLT1 header is also simple, containing a MAGIC string, the size of the section, and the number of colors stored in the table.

````
// 12/0xC bytes long
/*0x00*/ const string Magic = "CLT1";

/*0x04*/ int SectionSize;

/*0x08*/ short EntryCount;

/*0x0A*/ short Padding;
````
### Color
Colors are stored in RGBA8 format - that is, each component of the color is stored as a byte. Although the colors include an alpha component, the game does not appear to use it. It may actually be a placeholder to pad the color data to 4 bytes in length.

````
// 4 bytes long
/*0x00*/ byte RedComponent;

/*0x01*/ byte GreenComponent;

/*0x02*/ byte BlueComponent;

/*0x03*/ byte AlphaComponent;
````