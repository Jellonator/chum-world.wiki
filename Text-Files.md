# Text Files

Text files, which usually have the `type_id` of "TXT" (although not all files with a `type_id` of "TXT" are text files; for example, Python scrips have a type of "TXT" too), have a special format:

```C
struct Text {
    uint32_t size;
    char text[size];
};
```

Essentially, the first four bytes are the size of the file, and the rest of the file's data is the text content itself.