[Home](Home) » [File Formats](File-Formats) » [Common](Common) » [**BINA Format**](BINA-Format)

- Specification Version: 1.0
- Author(s): Radfordhound
- Rules:
	- All string/character data is encoded in ASCII, unless otherwise specified.
	
## What is the BINA Format?
The BINA format is a generic container format, designed to hold data in many different types,
ranging from set data (such as the [SOBJ Format](SOBJ-Format)) to simple lists (such as the [GISM Format](GISM-Format)),
even to full-fledged archives (such as Lost World's [PAC Format](PAC-Format))!

This specification will attempt to explain how the BINA format works in detail, while still being as simplistic as possible.

## The BINA Header
The BINA header comes in multiple forms depending on the game.

### Sonic Colors
Colors-specific Rules:

- All data is in big-endian, unless otherwise specified.
- All *offsets* (not sizes/lengths) in the following specification are relative to a 0x20 position, meaning
you must add 0x20 to them to get the absolute position, unless otherwise specified.

```csharp
class HEADER
{
	uint fileSize;
	uint offsetTableOffset; // The non-absolute offset to the BINA offset table explained below
	uint offsetTableLength;
	uint unknown1 = 0; // Appears to just be padding.
	
	ushort unknownFlag1;
	
	// Whether or not the Colors BINA "Footer Magic" is present.
	// Appears to be a boolean padded out to be 2 bytes for some reason.
	ushort isFooterMagicPresent;
	char[4] headerMagic = "\0\01B"; // The "1B" at the end could possibly be the version number and big/little endian flag?
	char[4] BINASignature = "BINA";
	uint unknown2 = 0; // Appears to just be padding.
}
```

![Colors Header Example](images/colors-header-example.png)

### Sonic Lost World
Lost-World specific rules:

- All *offsets* (not sizes/lengths) in the following specification are relative to a 0x40 position, meaning
you must add 0x40 to them to get the absolute position, unless otherwise specified.

```csharp
class HEADER
{
	char[4] BINASignature = "BINA";
	char[3] versionString = "200";
	char bigEndianFlag; // If this value is 'B' the file is big-endian, otherwise it's in little-endian.
	uint fileSize;
	ushort unknownFlag1 = 1;
	ushort unknownFlag2 = 0;
	
	char[4] DATASignature = "DATA";
	uint dataLength; // How long the file is from the beginning of "DATA" until the end.
	uint stringTableOffset; // The non-absolute offset to the BINA string table explained below.
	uint stringTableLength;
	
	uint offsetTableLength; // The length of the BINA offset table explained below.
	ushort headerPaddingAmount = 0x18; // How much padding there is at the end of the header
	ushort padding1 = 0; // Just two nulls here to pad headerPaddingAmount out to 4 bytes.
	byte[] padding2 = new byte[headerPaddingAmount];
}
```

![Lost World PC Header Example](images/lw-pc-header-example.png)
![Lost World Wii U Header Example](images/lw-wiiu-header-example.png)

## BINA String Tables
BINA String Tables are the easiest part of the BINA format - they're
literally just arrays of null-terminated strings, and that's it!

The only other thing to them is that the final string value is padded to a 0x4 offset.
So, for example, if the last string ends at 0x3DB (not divisible by 0x4) you add nulls until
it is divisible by 0x4, making the table end at 0x3DC.

![BINA String Table Example](images/bina-string-table-example.png)

**TODO: Add information for BINA offset tables and footers.**