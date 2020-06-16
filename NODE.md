A lot of data within the Node structure is dependent on the `resource_id`.

```C
struct Node {
    int32_t parent_node_id;
    int32_t unknown_node_ids[3];
    int32_t resource_id; // Depends on what this node is for; lighting nodes tend to use LIGHT files, particle nodes tend to use PARTICLE files, etc.
    NodeResourceUnion resource_union;
    uint32_t zero; // Always 0
    float floatv1[4]; // Unknown usage
    // ...
    
}
```

## NodeResourceUnion

```C
union NodeResourceUnion {
    NodeResourceUnion_LightFog lightfog;
    NodeResourceUnion_Path path;
    NodeResourceUnion_Data data;
}
```

```C
struct NodeResourceUnion_LightFog {
    int32_t zero; // Always 0
    int32_t light_id; // LIGHT file
    int32_t hfog_id; // HFOG file
}
```

This variant is used when `resource_id` is 0, or refers to a resource of type SPLINE, CAMERA, LIGHT, HFOG, COLLISIONVOL, or OMNI.

```C
struct NodeResourceUnion_Path {
    int32_t datatype_id;
    int32_t path_id;
    int32_t subtype_id;
}
```

This variant is used when `resource_id` refers to a resource of type LOD or SKIN.

```C
struct NodeResourceUnion_Data {
    int32_t datatype_id;
    int32_t data_id;
    int32_t subtype_id;
}
```

This variant is used when `resource_id` refers to a resource of type SURFACE, ROTSHAPE, MESH, or PARTICLES.
`data_id` is often the hash of the string that `subtype_id` hashes, but with "_DATA" concatenated to the end; for example, if `subtype_id` is the hash of "GOOBUBBLEPOP", then `data_id` is the hash of "GOOBUBBLEPOP_DATA".

| Resource Type | datatype_id (hash of) |
|---------------|-----------------------|
|       SURFACE |           SURFACEDATA |
|          SKIN |                  SKEL |
|      ROTSHAPE |          ROTSHAPEDATA |
|           LOD |               LODDATA |
|          MESH |              MESHDATA |
|     PARTICLES |         PARTICLESDATA |
