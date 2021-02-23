```C
struct Camera {
    TransformationHeader transform; // Unlike most files, transform.transform is junk
    float fov; // In radians. Typically ~0.873 (50°)
    uint32_t unk; // Always 0. Might be a float or int
    int32_t target; // Target node to look at I think (perhaps only during cutscenes)?
}
```