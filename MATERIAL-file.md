# MATERIAL files

The MATERIAL files contain information about materials. Generally, they apply information such as textures and reflection information to MESH files.

## Format

```C
struct Material {
    float color[4]; // Color multiplication between 0.0 and 1.0
    float unknown[3]; // Not sure, but it seems to correlate to UnknownFrame in MATERIALANIM
    float reflection_unknown[4]; // Not sure, but it might be used for reflections maps. If `reflection_texture_id` is 0, then this is junk.
    float transform[9]; // 3x3 matrix transform
    float junk1[5]; // Not sure, but it might be used for reflections maps. If `reflection_texture_id` is 0, then this is junk.
    char unknown[13]; // Not sure about this data; not worried about it right now
    int32_t texture_id; // The id of the BITMAP file for the texture. May be 0 to represent no texture.
    int32_t reflection_texture_id; // The id of the BITMAP file for the reflection texture. May be 0 to represent no texture.
};
```