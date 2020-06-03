# SURFACE files

This page is under development

# Format

```C
struct Surface {
    float unknown[4];
    float transform[16]; // 4x4 matrix
    char junk[16];
    uint16_t unknown2;
    uint16_t unknown3;
    uint32_t num_vertices;
    Vector3 vertices[num_vertices];
    uint32_t num_unk0;
    char unk0[24][num_unk0];
    uint32_t num_unk1;
    char unk1[24][num_unk1];
    uint32_t num_unk2;
    char unk2[140][num_unk2]; // not sure, but it contains a material reference
    uint32_t num_unk3;
    uint16_t unk3[4][num_unk3];
    uint32_t num_unk4;
    float unk4[3][num_unk4];
};
```