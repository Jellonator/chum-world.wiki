```C
struct GameObj {
    uint32_t num_prefabs;
    Prefab prefabs[num_prefabs];
}
```

GameObj is a list of objects that may be instanced, similar to prefabs in other game engines like Unity.

```C
struct Prefab {
    int32_t asset_type; // typically NODE
    int32_t subtype1;
    int32_t subtype2;
    Node node;
}
```

A single prefab. Typically contains NODE data.