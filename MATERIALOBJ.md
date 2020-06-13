# MATERIALOBJ files

MATERIALOBJ files are a very simple collection of references to MATERIALANIM files.

## Format

```C
struct MaterialObj {
    uint32_t num_bitmaps;
    uint32_t materialanims[num_bitmaps];
};
```

Each entry in `materialanims` is a reference to a MATERIALANIM file.