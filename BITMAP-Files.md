# BITMAP/"TGA"

The BITMAP files contain texture information.

The names of the files in the archives are based on their original file name, and does not always describe the file format that the image is in inside the archive. Because of this, the files with the extension ".TGA" are not actual TGA files.

## Header

The bitmap image starts with an 18 byte header. The header has the following format:

```C
struct BitmapHeader {
    uint32_t width; // width of the image
    uint32_t height; // height of the image
    char unknown[10]; // Unknown data
};
```

The unknown data is likely some kind of format information relating to color data. This should be researched further. Currently, only BITMAPs with the RGB565 color format have been tested.

## BITMAP format

```C
struct Bitmap {
    BitmapHeader header; // header
    uint8_t data[header.width * header.height]; // pixel data
    uint16_t palette[256]; // color palette
    char unknown[516];
}
```

Each byte in the bitmap's data is an index into the color palette for that specific pixel. The exact order of these pixels within the image is detailed later, under the "Pixel Layout" section.

The palette is a list of 256 RGB656 colors. Each entry in the palette is 16 bits. The first 5 bits represent the red channel, then the next 6 bits represent the green channel, and the final 5 bits represent the blue channel (so the entire color is RRRRRGGGGGGBBBBB).

The unknown data is likely meaningless junk data since it contains data that appears to be uninitialized.

## Pixel layout

The pixel data is broken up into 32 byte blocks. Each 'block' represents an 8x4 pixel area of the bitmap. These blocks are read sequentially, and are laid out from left to right, then top to bottom of the texture.

Here is a graphical overview of the block layout:

![Visual explanation of the bitmap block order](https://github.com/Jellonator/chum-world/blob/master/wikiassets/BlockExplain.png)