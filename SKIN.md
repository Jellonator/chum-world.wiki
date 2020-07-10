# SKIN files

## Format

```C
struct Skin {
    TransformationHeader tx; // subtype is always either 0 or 2
    uint32_t num_meshes;
    int32_t mesh_ids[num_meshes]; // May be SURFACE if subtype is 2
    uint32_t zero; // always 0
    uint32_t num_sections;
    SkinSection sections[num_sections];
    uint8_t has_anims;
    // if has_anims is true:
    uint32_t num_anim_entries;
    AnimEntry anim_entries[num_anim_entries];
    uint32_t zero2; // Always 0
    // end if
    uint32_t num_unknown_entries;
    UnknownEntry unknown_entries[num_unknown_entries];
}
```

Note that `Skin.tx.subtype` is always either 0 or 2. Subtype 0 always contains MESH id's in `Skin.mesh_ids`, but subtype 2 make contain MESH or SURFACE ids in `Skin.mesh_ids`.

```C
struct SkinSection {
    int32_t vertexgroup_id;
    uint32 num_subsections;
    SkinSubsection subsections[num_subsections];
}
```

`SkinSection.vertexgroup_id` is the CRC32 hash of the vertex group name. Note that the vertex group's name may not necessarily be defined in the NGC file, so you may not always be able to get a name out of it.

```C
struct SkinSubsection {
    uint16_t unknown; // Possibly relates to what kind of data is being applied to the mesh
    uint32_t num_entries1;
    SkinEntry entries1[num_entries1];
    uint32_t num_entries2;
    SkinEntry entries2[num_entries2];
}
```

```C
struct SkinEntry {
    uint32_t unknown_index;
    float unknown_value;
}
```

```C
struct AnimEntry {
    uint32_t anim_symbol_enum;
    int32_t anim_id; // reference to an ANIMATION file
}
```

For more information on `AnimEntry.anim_symbol_enum`, see the [Animation Symbol Enum page](https://github.com/Jellonator/chum-world/wiki/Animation-Symbol-Enum).

```C
struct UnknownEntry {
    uint32_t num_a; // usually 1
    uint32_t a[num_a];
    uint32_t num_b; // usually 1
    uint32_t b[num_b];
}
```