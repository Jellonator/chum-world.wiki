```C
struct Lod {
    uint8_t has_section_unk1;
    // if has_section_unk1 == 1:
        float unk1[4];
    // end if
    uint8_t has_section_unk2;
    // if has_section_unk2 == 1:
        float unk2[4];
    // end if
    uint8_t has_section_unk3;
    // if has_section_unk3 == 1:
        float unk3[9];
    // end if
    uint8_t has_section_unk4;
    // if has_section_unk4 == 1:
        Mat4x4 unk4_transform;
        char unk4_junk[16];
    // end if
    uint8_t has_section_unk5;
    // if has_section_unk5 == 1:
        // unknown
    // end if
    uint8_t has_section_unk6; // Always 0
    uint8_t has_section_unk7;
    // if has_section_unk7 == 1:
        
    // end if
}
```