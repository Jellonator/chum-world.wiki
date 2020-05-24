# MATERIALOBJ files

MATERIALOBJ files are a very simple collection of references to BITMAP files. They often just refer to textures that need to be loaded for menus.

## Format

```C
struct MaterialObj {
    uint32_t num_bitmaps;
    uint32_t bitmaps[num_bitmaps];
};
```

Each entry in `bitmaps` is a reference to a BITMAP file.