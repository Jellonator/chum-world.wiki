```C
struct GameObj {
    uint32_t num_objects;
    GameObjInstance objects[num_objects];
}
```

```C
struct GameObjInstance {
    int32_t type_id;
    int32_t subtype_ids[2];
    uint32_t unknown1[4]; // Usually {0, 0, 0, 0}
    int32_t file_id; // Usually either TLOD or PARTICLE files
    uint32_t unknown2[2];
    int32_t subtype_id2;
    //...
}
```