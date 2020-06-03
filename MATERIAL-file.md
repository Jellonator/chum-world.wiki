# MATERIAL files

The MATERIAL files contain information about materials. Generally, they apply information such as textures and reflection information to MESH files.

## Format

```C
struct Material {
    char unknown[101]; // 
    int32_t texture_id; // The id of the BITMAP file for the texture
    int32_t reflection_texture_id; // The id of the BITMAP file for the reflection texture
};
```