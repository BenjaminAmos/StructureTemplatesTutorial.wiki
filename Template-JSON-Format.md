### Requirements
For this page, it would be preferable to have prior experience with editing JSON files.
An understanding of the Entity-Component-System model would also be useful,
most notable the prefab files used for constructing them. The Terasology wiki provides
a comprehensive overview of this [here](https://github.com/MovingBlocks/Terasology/wiki/Entity-System-Architecture).

### Example
This page will describe the JSON generated for the [Building the template](Create-Template-Build)
section. It should similar to the JSON below.
```json
{
    "StructureTemplate": {
    },
    "SpawnBlockRegions": {
        "regionsToFill": [
            { "blockType": "Core:torch.FRONT", "region": { "min": [-2, 2, -1], "size": [1, 1, 1]}},
            { "blockType": "Core:torch.FRONT", "region": { "min": [2, 2, -1], "size": [1, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-5, 1, -13], "size": [1, 4, 3]}},
            { "blockType": "core:Plank", "region": { "min": [-1, 1, -13], "size": [1, 4, 3]}},
            { "blockType": "core:Plank", "region": { "min": [-3, 0, -11], "size": [1, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 4, -1], "size": [5, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 1, 0], "size": [1, 3, 2]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 4, 0], "size": [2, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-1, 5, 0], "size": [3, 1, 2]}},
            { "blockType": "core:Plank", "region": { "min": [1, 4, 0], "size": [2, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [2, 1, 0], "size": [1, 3, 2]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 4, 1], "size": [5, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 1, 2], "size": [5, 4, 1]}},
            { "blockType": "engine:air", "region": { "min": [-5, 1, -14], "size": [5, 4, 1]}},
            { "blockType": "engine:air", "region": { "min": [-3, 1, -8], "size": [1, 1, 1]}}
        ]
    }
}
```

### Overview
The structure template UI generates the JSON code needed for an entity
(stored in a ".prefab" file). The actual structure though is contained within a
SpawnBlockRegions component, which lists all the block regions to fill. Specifing regions
of blocks, rather than the indivdiual blocks themselves reduces the size of the resultant
files, which is useful in reducing the size of the files.

### The StructureTemplate component
#### Relevant JSON
```json
"StructureTemplate": {
},
```

#### Description
This component allows the structure template system to detect the parent entity as a
structure template. It also provides information about the structure type and spawn chance.
This requires providing the relavent fields e.g.
```json
"StructureTemplate": {
    "type": "myModule:myStructureType",
    "spawnChance": 60
},
```

### The SpawnBlockRegions component
#### Relevant JSON
```json
"SpawnBlockRegions": {
    "regionsToFill": [
        { "blockType": "Core:torch.FRONT", "region": { "min": [-2, 2, -1], "size": [1, 1, 1]}},
        { "blockType": "Core:torch.FRONT", "region": { "min": [2, 2, -1], "size": [1, 1, 1]}},
        { "blockType": "core:Plank", "region": { "min": [-5, 1, -13], "size": [1, 4, 3]}},
        { "blockType": "core:Plank", "region": { "min": [-1, 1, -13], "size": [1, 4, 3]}},
        { "blockType": "core:Plank", "region": { "min": [-3, 0, -11], "size": [1, 1, 1]}},
        { "blockType": "core:Plank", "region": { "min": [-2, 4, -1], "size": [5, 1, 1]}},
        { "blockType": "core:Plank", "region": { "min": [-2, 1, 0], "size": [1, 3, 2]}},
        { "blockType": "core:Plank", "region": { "min": [-2, 4, 0], "size": [2, 1, 1]}},
        { "blockType": "core:Plank", "region": { "min": [-1, 5, 0], "size": [3, 1, 2]}},
        { "blockType": "core:Plank", "region": { "min": [1, 4, 0], "size": [2, 1, 1]}},
        { "blockType": "core:Plank", "region": { "min": [2, 1, 0], "size": [1, 3, 2]}},
        { "blockType": "core:Plank", "region": { "min": [-2, 4, 1], "size": [5, 1, 1]}},
        { "blockType": "core:Plank", "region": { "min": [-2, 1, 2], "size": [5, 4, 1]}},
        { "blockType": "engine:air", "region": { "min": [-5, 1, -14], "size": [5, 4, 1]}},
        { "blockType": "engine:air", "region": { "min": [-3, 1, -8], "size": [1, 1, 1]}}
    ]
}
```

#### Description
This component specifies the blocks that the structure comprises of. It has only one field,
a list of [```RegionToFill```](https://github.com/Terasology/StructureTemplates/blob/2ef7ba614282da2cf6c9fd255ee666d8ee8b2c1c/src/main/java/org/terasology/structureTemplates/components/SpawnBlockRegionsComponent.java#L35-L38) objects,
which is simply a plain Java Object container that consists of a block type and the region that it occupies.
A region consists of a origin point and the size of the region (see the [```Region3i```](https://github.com/MovingBlocks/Terasology/blob/c780fd54d0e9ca5f210f160bfd1821cda2d204fa/engine/src/main/java/org/terasology/math/Region3i.java) class for more information).

### The SpawnStructureAction component
#### Relevant JSON
```json
"SpawnStructureAction": {}
```

#### Description
This component makes the prefab usable as a spawner for the template that it defines.

### The CheckBlockRegionCondition component
#### Relevant JSON
```json
"CheckBlockRegionCondition" : {
    "checksToPerform": [
        {"condition": "StructureTemplates:IsGroundLike", "region" :{"min": [-1, 0, 0], "size": [3, 4, 3]}}
    ]
},
```

#### Description
This component specifies the requirements that must be met for a template to be spawned
at a location. It contains a list of objects consisting of a condition type (defined in another prefab)
and the region that must meet this condition.

For the example above, it was intended to ensure that the structure could only be placed
under the ground, so that all the blocks that it replaces were "ground-like".

### Next: [Using Structure Templates in modules](Template-Module)