# TXT Files

Text files, which usually have the `type_id` of "TXT" (although not all files with a `type_id` of "TXT" are text files; for example, Python scrips have a type of "TXT" too), have a special format:

```C
struct Text {
    uint32_t size;
    char text[size];
};
```

Essentially, the first four bytes are the size of the file, and the rest of the file's data is the text content itself.

## PYC files

Some TXT files have the extension ".PYC". These are compiled Python scripts, although a method of decompiling them is not yet known.

## TRS files

Some TXT files have the extension ".TRS". These files are used by Jimmy Neutron: Boy Genius to store translation data for each level. Each TRS file contains many smaller text files, but the exact format is unknown.