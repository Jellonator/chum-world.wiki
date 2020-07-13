```C
struct Animation {
    float length; // Length of the animation (in seconds)
    uint16_t unk2; // Interpolation?
    uint32_t num_unk3;
    Unk3 unk3[num_unk3];
    // ...
}
```

```C
struct Unk3 {
    uint16_t unk1; // Always 0xFFFF
    uint16_t interpolation; // Unsure
    uint32_t num_frames;
    Unk3Frame frames[num_frames];
}
```

```C
struct Unk3Frame {
    uint16_t frame;
    uint16_t unk1;
    float unk2[3];
}
```