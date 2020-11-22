```C
struct GameObj {
    uint32_t num_prefabs;
    Prefab prefabs[num_prefabs];
}
```

GameObj is a list of objects that may be instanced, similar to prefabs in other game engines like Unity.

```C
struct Prefab {
    int32_t asset_type; // Always the hash of "NODE"
    int32_t subtype1; // Assumedly the id by which this prefab is referred to?
    int32_t subtype2; // Always equivalent to subtype1
    Node node; // Actual Node data embedded into the prefab
}
```

A single prefab. Typically contains NODE data.