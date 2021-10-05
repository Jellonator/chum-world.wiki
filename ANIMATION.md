# ANIMATION

This is the very first file type to be structured using decompilation! 

```C
struct Animation {
    float length;
    uint16_t unk;
    uint32_t numAnimationMeshes;
    AnimationMesh animationMeshes[numAnimationMeshes];
    uint32_t numAnimationNodes;
    AnimationNode animationNodes[numAnimationNodes];
    uint32_t numAnimationMaterials;
    AnimationMaterial animationMaterials[numAnimationMaterials];
}
```

```C
struct AnimationMesh {
    int32_t name;
    uint16_t unk;
    KeyFramerFloat track;
}
```

```C
struct AnimationNode {
    int32_t name;
    uint16_t unk;
    KeyFramerVec3fComp track1;
    KeyFramerRot track2;
    KeyFramerVec3fComp track3;
    KeyFramerMessage track4;
}
```

```C
struct AnimationMaterial {
    int32_t name;
    uint16_t unk;
    KeyFramerFloat track1;
    KeyFramerFloat track2;
    KeyFramerFloat track3;
    KeyFramerFloat track4;
    KeyFramerFloat track5;
    KeyFramerVec3fComp track6;
    KeyFramerVec3fComp track7;
    KeyFramerFloat track8;
}
```

```C
struct KeyFramerFloat {
    uint16_t interp;
    uint32_t num_frames;
    struct KeyFloat {
        uint16_t frame;
        uint16_t junk;
        Vector3 data;
    }
    KeyFloat frames[num_frames];
}
```

```C
struct KeyFramerVec3fComp {
    uint16_t interp;
    uint32_t num_frames;
    struct KeyVec3fComp {
        uint16_t frame;
        uint16_t unk[9];
    }
    KeyVec3fComp frames[num_frames];
}
```

```C
struct KeyFramerRot {
    uint16_t interp;
    uint32_t num_frames;
    struct KeyRot {
        uint16_t frame;
        uint16_t unk[9];
    }
    KeyRot frames[num_frames];
}
```

```C
struct KeyFramerMessage {
    uint16_t interp;
    uint32_t num_frames;
    struct Message {
        uint32_t unk1;
        uint32_t unk2;
        // if unk1 in [0x11, 0x12, 0x13]:
            uint32_t strlen; // will create a buffer overflow if >= 144
            char data[strlen];
        int32_t name;
    }
    struct KeyMessage {
        uint16_t frame;
        uint16_t unk[9];
    }
    KeyMessage frames[num_frames];
}
```