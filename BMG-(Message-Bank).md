**BMG**, likely short for **B**inary **M**essa**G**e, is a file format that Nintendo used in several of its games in the GameCube and Wii/DS eras. Each game uses a slightly different version of the format. The version documented here is the one found in *The Legend of Zelda: The Wind Waker*.

## Header
The BMG file header contains a MAGIC string followed by data about the file, including size, section count, and encoding. Structures in the file appear to be padded to 32 bytes, so although the header is 32/0x20 bytes long, only 17/0x11 bytes contain data.

The layout of the header data is described here.
```
// 32/0x20 bytes long
/*0x00*/ const string MAGIC = "MESGbmg1";

/*0x08*/ int FileSize;

/*0x0C*/ int SectionCount;

/*0x10*/ byte Encoding;

// The remaining 15/0xF bytes bytes are padding
```

## INF1
The INF1 section holds the file's message data. It is comprised of a header and an array of entries.

### Header
The header consists of a magic, "INF1", followed by the size of the section, the number of entries, and the size of each entry.

````
//0x10/16dec bytes long
/*0x00*/ const string MAGIC = "INF1";

/*0x04*/ int SectionSize;

/*0x08*/ short EntryCount;

/*0x0A*/ short EntrySize;

// The remaining 4 bytes are padding
````
### Entries
Entries hold the actual message data. There is one entry for each message contained in the file. In *The Wind Waker*, message entries are 24/0x18 bytes long, and are comprised of the following fields:
````
// 24/0x18 bytes long in TWW
/*0x00*/ int StringOffset;

/*0x04*/ short StringID;

/*0x06*/ short ItemPrice;

/*0x08*/ short NextMessageID;

/*0x0A*/ short UnknownField3;

/*0x0C*/ byte TextBoxType;

/*0x0D*/ byte DrawType;

/*0x0E*/ byte BoxPosition;

/*0x0F*/ byte ItemID;

/*0x10*/ byte Unknown1;

/*0x11*/ byte InitialSoundId;

/*0x12*/ byte InitialCameraBehavior;

/*0x13*/ byte InitialSpeakerAnim;

/*0x14*/ byte Unknown5;

/*0x15*/ short NumLines;

/*0x17*/ byte Padding;
````
## DAT1

The DAT1 section is a bank of null-terminated strings preceded by a simple header.

### Header
DAT1's header consists only of the MAGIC string and the section size.
````
// 8 bytes long
/*0x00*/ const string MAGIC = "DAT1";

/*0x04*/ int SectionSize;
````

### String Bank
As stated above, the data after the DAT1 header is a bank of null-terminated strings. Note, however, that after the header is a singly byte that offsets the first message's string data by 1. This is likely used to prevent errors if somehow a message were to specify a string offset of zero. If this were the case, the game would create an empty textbox.