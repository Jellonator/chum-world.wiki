```C
struct Animation {
    float length; // Length of the animation (in seconds)
    uint16_t unk2; // [0, 3]
    uint32_t num_unk3;
    Unk3 unk3[num_unk3];
    // ...
}
```

```C
struct Unk3 {
    int32_t group_id;
    uint16_t unk1; // Always 0xFFFF
    uint16_t interpolation;
    uint32_t num_frames;
    Frame<Vector3> frames[num_frames];
}
```

```C
struct Frame<T> {
    uint16_t frame;
    char junk[2];
    T value;
}
```