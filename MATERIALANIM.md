# MATERIALANIM files

These are used to animate textures. For example, a texture may be horizontally scrolled over its lifetime.

# MATERIALANIM format

```C
struct MaterialAnimation {
    uint8_t unknown1;
    float length; // Length of the animation in seconds (multiply by 60 for frames)
    uint16_t unknown3; // Always 1
    uint32_t num_texture_frames;
    TextureFrame texture_frames[num_texture_frames];
    uint16_t unknown4; // Always 2
    uint32_t num_scroll_frames;
    ScrollFrame scroll_frames[num_scroll_frames];
    uint16_t unknown5; // Always either 2 or 3
    uint32_t num_stretch_frames;
    StretchFrame stretch_frames[num_stretch_frames];
    uint16_t unknown6; // Always either 2 or 3
    uint32_t num_rotate_frames;
    RotateFrame rotate_frames[num_rotate_frames];
    uint16_t unknown7;
    uint32_t num_color_frames;
    ColorFrame color_frames[num_color_frames];
    uint16_t unknown8;
    uint32_t num_unknown_frames;
    UnknownFrame unknown_frames[num_unknown_frames];
    uint16_t unknown9;
    uint32_t num_alpha_frames;
    AlphaFrame alpha_frames[num_alpha_frames];
    uint16_t unknown10;
    uint32_t num_unknownpart1_frames;
    UnknownFramePart unknownpart1_frames[num_unknownpart1_frames];
    uint16_t unknown11;
    uint32_t num_unknownpart2_frames; // always equal to num_unknownpart1_frames
    UnknownFramePart unknownpart2_frames[num_unknownpart2_frames];
    uint16_t unknown12;
    uint32_t num_unknownpart3_frames; // always equal to num_unknownpart1_frames
    UnknownFramePart unknownpart3_frames[num_unknownpart3_frames];
    int32_t material_id; // ID of a MATERIAL
}
```

```C
struct TextureFrame {
    int32_t bitmap_id;
    uint16_t frame;
}
```

```C
struct ScrollFrame {
    uint16_t frame;
    uint16_t unknown;
    float scroll_x; // X scroll value.
    float scroll_y; // Y scroll value.
}
```

```C
struct StretchFrame {
    uint16_t frame;
    uint16_t unknown;
    float stretch_x; // X stretch factor (origin is center)
    float stretch_y; // Y stretch factor (origin is center)
}
```

```C
struct RotationFrame {
    uint16_t frame;
    uint16_t unknown;
    float rotation; // Texture rotation (origin is center)
}
```

```C
struct ColorFrame {
    uint16_t frame;
    uint16_t unknown;
    float red; // between 0 and 1
    float green; // between 0 and 1
    float blue; // between 0 and 1
}
```

```C
struct UnknownFrame {
    uint16_t frame;
    uint16_t unknown;
    float values[3]; // Unsure
}
```

```C
struct AlphaFrame {
    uint16_t frame;
    uint16_t unknown;
    float alpha;
}
```

```C
struct UnknownFramePart {
    uint16_t frame;
    uint16_t unknown;
    char unk[4];
}
```