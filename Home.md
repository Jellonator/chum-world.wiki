# Chum World wiki

This is mostly just a documentation of all of the known structures and their contents. See the sidebar for more details.

## Archive format

Format for the NGC/DGC or NPS/DPS archive format: https://github.com/Jellonator/chum-world/wiki/TotemTech-Archive

## Pages for individual file formats

| type | uses |
|------|------|
| ANIMATION | Unknown, but most likely related to animations |
| [BITMAP](https://github.com/Jellonator/chum-world/wiki/BITMAP-Files) | Textures/bitmap data |
| CAMERA | Unknown but most likely related to cameras |
| CAMERAZONE | Unknown but most likely related to cameras |
| COLLISIONVOL | Unknown, but most likely related to collision shapes |
| GAMEOBJ | Unknown |
| HFOG | Unknown, but most likely related to fog |
| [LIGHT](https://github.com/Jellonator/chum-world/wiki/LIGHT) | Directional lights, still mostly unknown |
| LOD | Unknown, but most likely means "Level of Detail" |
| [MATERIAL](https://github.com/Jellonator/chum-world/wiki/MATERIAL-file) | Still partially unknown, but it is related to applying textures to MESH files, and contains references to BITMAP files |
| [MATERIALANIM](https://github.com/Jellonator/chum-world/wiki/MATERIALANIM-file) | Contains information about animated materials. This allows for texture animations, such as flowing water. |
| [MATERIALOBJ](https://github.com/Jellonator/chum-world/wiki/MATERIALOBJ-files) | A list of MATERIALANIM references. |
| [MESH](https://github.com/Jellonator/chum-world/wiki/MESH-files) | 3D mesh data
| NODE | Node data, arranges game objects as some kind of node tree |
| [OCCLUDER](https://github.com/Jellonator/chum-world/wiki/OCCLUDER) | Still partially unknown, might be related to either ambient occlusion or occlusion culling |
| [OMNI](https://github.com/Jellonator/chum-world/wiki/OMNI) | Unknown, probably some kind of omni light? (light that emits in all directions) |
| PARTICLES | Particle emitter data |
| [ROTSHAPE](https://github.com/Jellonator/chum-world/wiki/ROTSHAPE) | Rotating shapes that face the camera. |
| RTC | Unknown, but probably related to cutscenes (Real Time Custscene?) |
| SKIN | Somehow related to MESH format |
| [SOUND](https://github.com/Jellonator/chum-world/wiki/SOUND-files) | Sound effect data |
| [SPLINE](https://github.com/Jellonator/chum-world/wiki/SPLINE) | Used for 3D paths (e.g. Jellyfish or the Squidward race) |
| [SURFACE](https://github.com/Jellonator/chum-world/wiki/SURFACE-files) | 3D Surface files, used for level geometry and collision shapes. |
| [TXT](https://github.com/Jellonator/chum-world/wiki/TXT-Files) | Text files, translation data, and compiled Python scripts. |
| [USERDEFINE](https://github.com/Jellonator/chum-world/wiki/USERDEFINE-files) | Custom tags applied to NODE files. |
| [WARP](https://github.com/Jellonator/chum-world/wiki/WARP) | Exact usage is unknown, but they most likely are used to warp the player to different areas. The format is fairly simple. |
| WORLD | World data, contains the layout of all of the entities. |

## Common structures

Here are some common structures that appear throughout the games' data:

```C
struct Vector3 {
    float x;
    float y;
    float z;
}
```

```C
struct Vector2 {
    float x;
    float y;
}
```

```C
struct Mat4x4 {
    float transform[16];
}
```


```C
struct Mat3x3 {
    float transform[9];
}
```

## Transformation header

Many files contain a 96 byte header that consists of the following data:

```C
struct TransformationHeader{
    float unknown[4];
    Mat4x4 transform;
    char junk[16];
    uint16_t type;
    uint16_t subtype; // ?
    // Rest of file's data begins here
}
```

These are the file types that contain this structure:

| Name         | Type | Valid Subtypes |
|:-------------|-----:|---------------:|
| SURFACE      |  1 | 392, 396 |
| SPLINE       |  2 | 56, 184, 312, 440 |
| SKIN         |  3 | 0, 2 |
| ROTSHAPE     |  4 | 0 |
| LOD          |  5 | 0, 2 |
| MESH         |  6 | 0, 4 |
| OCCLUDER     | 10 | 56 |
| CAMERAZONE   | 11 | 56 |
| LIGHT        | 12 | 48 |
| HFOG         | 13 | 48 |
| COLLISIONVOL | 14 | 16 |
| OMNI         | 16 | 0 |
| PARTICLES    | 18 | 96 |

The purpose of the `subtype` value is unknown.

## Other information

Junk Data: https://github.com/Jellonator/chum-world/wiki/Junk-data