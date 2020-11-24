```C
struct CollisionVol {
    TransformationHeader theader;
    uint32_t unk1; // Always 1
    Mat4x4 local_transform;
    Mat4x4 local_transform_inv;
    uint32_t unk2;
    uint32_t unk3;
    int32_t node_ids[10];
    float unk4[10];
    uint32_t num_unk5;
    int32_t unk5[num_unk5]; // Some kind of trigger ID? e.g. LVL_BBEX_KFR65
    uint32_t num_bitmaps;
    int32_t bitmaps[num_bitmaps]; // Why????
    int32_t volume_type; // See Volume Types sectinon
    uint32_t unk6; // Always 0
}
```

`CollisionVol.node_ids` is treated as a sequential array of up to 10 different node IDs.

## Volume Types (ROTFD)

Name is the name of the volume type from the NGC name table.
ID hash is the hash of the name.
Count is the number of observed volumes between both ROTFD and Jimmy.
Bitmaps is the observed number of bitmaps used by each type.
unk4 is the observed number of unk5 entries used by each type.
nodes is the observed number of nodes (`node_ids`) used by each type.

|     ID hash |                    Name | Count | Bitmaps  |    unk5 |   nodes |
|------------:|------------------------:|----:|:-----------|:--------|:--------|
|           0 |                         | 88  | 0, 9       | 0-13    | 0       |
|    74554739 |    VOLUME_CHANGECOSTUME | 21  | 0          | 0       | 0, 2    |
|   397848884 |      VOLUME_SPRINGBOARD | 18  | 0          | 1       | 0       |
|  1547744879 |         VOLUME_TELEPORT | 142 | 0          | 0       | 0-3     |
|  1966441230 |     VOLUME_CHECKLIST_IN | 5   | 0          | 0       | 1, 2, 4 |
|  2021227755 |     VOLUME_CONTAINER_IN | 1   | 0          | 0       | 9       |
| -1673415412 | VOLUME_CAMERAPLAYERSTOP | 5   | 0, 1       | 1, 3    | 0, 2    |
| -1593503725 |           VOLUME_SCRIPT | 18  | 0, 1       | 0, 1, 4 | 0-2     |
| -1374832904 |            VOLUME_FORCE | 24  | 0          | 0, 1, 5 | 0       |
|  -899845389 |    VOLUME_CARRYINANDOUT | 1   | 0          | 0       | 0       |
|  -765585319 |                  PUZZLE | 7   | 0          | 0       | 9       |
|  -764248191 |         VOLUME_MAINMENU | 4   | 1          | 1       | 0       |
|  -154351947 |       VOLUME_CHECKPOINT | 57  | 0, 1       | 0       | 2       |
|  -139769682 |           VOLUME_CANNON | 15  | 0          | 0, 1    | 2       |

## Volume Types (Jimmy)

|     ID hash |                    Name | Count | Bitmaps  |    unk5 |   nodes |
|------------:|------------------------:|----:|:-----------|:--------|:--------|
|           0 |                         | 140 | 0, 1, 2, 9 | 0-13    | 0-2     |
|    74554739 |    VOLUME_CHANGECOSTUME | 4   | 0          | 0       | 0       |
|   277469731 |           PHOTOBOOTHVOL | 1   | 1          | 2       | 1       |
|   397848884 |      VOLUME_SPRINGBOARD | 1   | 0          | 0       | 0       |
|   540333511 |       EGGGENTOPOFPILLAR | 3   | 0          | 0       | 2       |
|   661928714 |         ASTEROIDGAMEVOL | 1   | 0          | 0       | 2       |
|   669819658 |       CRTCPLAYNOWVOLUME | 1   | 0          | 1       | 0       |
|   789087382 |       LEVELACCESSVOLUME | 1   | 0          | 0       | 6       |
|   915532049 |                 VOLTALK | 4   | 0          | 0       | 3       |
|   917636204 | TUNEMUSICANDSOUNDVOLUME | 4   | 1          | 0       | 0       |
|  1029515930 |        ENDOFLEVELVOLUME | 6   | 0          | 0       | 0       |
|  1106256880 |        CVOLRTC_DEFENDER | 3   | 0          | 0       | 1       |
|  1195075971 |               DAMAGEVOL | 4   | 0          | 0       | 0       |
|  1351064596 |     GENERICIN_OUTVOLUME | 2   | 0          | 0       | 0       |
|  1358787463 |            CONDITIONMGR | 27  | 0          | 0, 1, 3 | 0-8     |
|  1547744879 |         VOLUME_TELEPORT | 51  | 0          | 0, 1    | 0-3     |
|  1634157588 |        CHKPTVOLUMEAGENT | 68  | 0          | 0, 1    | 2-4     |
|  1635221070 |           ROCKETGAMEVOL | 1   | 0          | 0       | 2       |
|  1793095172 |            VOLRTCINGAME | 1   | 0          | 0       | 1       |
|  1850523672 |       GODDARDHEADVOLUME | 19  | 0          | 0       | 0, 1    |
|  1934309992 |           GAMEOBJVOLUME | 1   | 0          | 0       | 1       |
|  2074539894 |        PROGRAMMERVOLUME | 6   | 1, 3       | 0       | 0, 6    |
| -2067115505 |         EGGGENERATORVOL | 1   | 0          | 0       | 10      |
| -1851054760 |    MATERIALANIMATIONVOL | 1   | 1          | 0       | 1       |
| -1773901220 |        FRONTENDCAMERA2D | 7   | 0          | 0       | 2, 3, 5 |
| -1684167314 |          PARTICLEVOLUME | 3   | 0          | 0       | 3, 9    |
| -1522579794 |         GOTOLEVELVOLUME | 40  | 0          | 0       | 0-3     |
| -1374832904 |            VOLUME_FORCE | 26  | 0          | 0       | 0, 1    |
| -1271777057 |          CONVEYERVOLUME | 6   | 0          | 0       | 2       |
|  -705325263 |              LIFTVOLUME | 7   | 0          | 0       | 0, 1    |
|  -690617338 |             CAGEMANAGER | 1   | 0          | 0       | 7       |
|  -689139344 |            PIPESLIDEVOL | 1   | 0          | 3       | 1       |
|  -613519528 |           CVOLRTCEOL_L1 | 2   | 0          | 0       | 0       |
|  -498831880 |             DEATHVOLUME | 43  | 0          | 0       | 0       |
|  -389600045 |   KEYFRAMEDANIMATIONVOL | 3   | 0          | 1, 2    | 1       |
|  -139769682 |           VOLUME_CANNON | 1   | 0          | 0       | 2       |
|   -91323204 |         ROCKRESETVOLUME | 3   | 0          | 0       | 3       |
|   -51248354 |       WORMCAMERAMANAGER | 1   | 0          | 0       | 3       |


\* Based on observed values in ROTFD