```C
struct HFog {
    TransformationHeader transform;
    Vector3 color; // RBG color I think? don't take my word on it
    bool unk0; // Always True (1)
    char junk0[3]; // padding for `unk0`
    Vector3 translation; // Translation?
    Vector3 scale; // Scale?
    Quat rotation; // Rotation?
    Mat4x4 unk5; // Some kind of transform, based on `scale`, `translation`, and `rotation`
    Mat4x4 unk6; // NOT an inverse of unk5, no idea what it's based on
}
```