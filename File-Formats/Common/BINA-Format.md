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
		char[4] BINASignature = "BINA";
		uint unknown2 = 0; // Appears to just be padding.
	}
```

**TODO: Add information for LW's BINA header as well as BINA string tables, offset tables, and footers.**