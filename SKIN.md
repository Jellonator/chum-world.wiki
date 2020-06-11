# SKIN files

## Format

```C
struct Skin {
    float unknown[4];
    Mat4x4 transform;
    char junk[16];
    uint16_t unknown2;
    uint16_t unknown3;
    uint32_t num_meshes;
    int32_t mesh_ids[num_meshes];
    ... // Unknown
    uint32_t num_unk;
    uint32_t unk[2][num_unk];
}
```