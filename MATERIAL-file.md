# MATERIAL files

The MATERIAL files contain information about materials. Generally, they apply information such as textures and reflection information to MESH files.

## Format

```C
struct Material {
    float color[4]; // Color multiplication between 0.0 and 1.0
    float unknown[3]; // Not sure, but it seems to correlate to UnknownFrame in MATERIALANIM
    char junk0[4];
    float transform[9]; // 3x3 matrix transform
    char junk1[20];
    char unknown[13]; // Not sure about this data; not worried about it right now
    int32_t texture_id; // The id of the BITMAP file for the texture
    int32_t reflection_texture_id; // The id of the BITMAP file for the reflection texture
};
```