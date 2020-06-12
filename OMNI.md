# OMNI files

Represents an Omnilight, a light source that emits light in all directions.

## Format

```C
struct Omni {
    float unknown[4];
    Mat4x4 transform;
    char junk[16];
    uint16_t file_type; // Always 16 to represent OMNI
    uint16_t file_subtype; // Always 0
    float color[3]; // RGB color
    uint8_t unknown2; // Always 1
    char junk2[3];
    float unknown3[2]; //  Probably related to range/attenuation?
}
```