### Getting the origin block
To obtain a template origin block, first obtain a toolbox (see the [Toolbox](Toolbox-Tool#getting-the-tool) page for more information).
Then use the toolbox (right-click when it is in your hand) to open the toolbox UI.

Then, open the "Structure Template Tools" sub-tree (show below) and select the
"StructureTemplates:StructureTemplateOrigin" tool.
Click the "Get Item" button in the bottom-right corner to get the block.

![An image of the build tools dropdown, showing the StructureTemplateOrigin,
structureTemplateGenerator, StructurePlaceholder and wallReplacer tools.
](Images/ToolboxUI-Tools.PNG)

### Setting-up the template
Place the origin block at the centre of where you want to build the template.
Make sure that it is one-block below the surface (e.g that it is at the same level as
the ground is). This prevents the template from being spawned in the ground,
instead of on-top of it.

Then, interact with the block (using the `e` key) to open its properties UI.

![A UI screen showing several buttons for controlling the template.
It contains two checkboxes, the "Record block addition" checkbox
and the "Record block removal" checkbox.](Images/Template-Properties-UI.PNG)

A brief description of the function of each button is linked to below.
The template UI screen:
* [The Edit Structure Template Properties button](#edit-structure-template-properties-button)
* [The make edit region box-shaped button](#make-edit-region-box-shaped-button)
* [The selected to clipboard button](#selected-to-clipboard-button)
* [The copy underground condition button](#copy-underground-condition-button)
* [The create spawner button](#create-structure-spawner-button)
* [The create template item button](#create-structure-template-item-button)
* [The record block addition checkbox](#record-block-addition-checkbox)
* [The record block removal checkbox](#record-block-removal-checkbox)

Now, set the "Record block addition" checkbox to on. This will be needed for the [Building the template](Create-Template-Build) page.

### Template UI Elements
#### Edit Structure Template Properties button
This button opens a sub-menu which allows to to edit the template spawn attributes.
There are two attributes:
* Type: the type of template that this is (e.g. a big room, small room, stair etc.)
* Spawn Chance: The probablity that this will spawn when chosen at random against all the other templates of the current type.

![A UI containing a dropdown for a spawn type and spawn chance.](Images/Template-Properties-Attributes-UI.PNG)

#### Make edit region box-shaped button
This button opens a sub-menu which allows you to edit the bounds (relative to the origin) of the blocks to be included in the template.

Elements:
* Min: the offset from the origin of the structure's region.
* Size: the size, in the x, y and z axes, of the structure's region. 

![A UI containing a series of fields relating to the bounds of the template.](Images/Template-Properties-Bounds-UI.PNG)

#### Selected to Clipboard button
This copies the JSON for the structure as a prefab into the system clipboard
(to see it, just paste it into your preferred text editor).

Example:
```json
{
    "StructureTemplate": {
    },
    "SpawnBlockRegions": {
        "regionsToFill": [
            { "blockType": "Core:Brick", "region": { "min": [-1, 0, 0], "size": [1, 1, 1]}},
            { "blockType": "engine:air", "region": { "min": [-1, 1, 0], "size": [3, 2, 1]}},
            { "blockType": "engine:air", "region": { "min": [0, 0, 0], "size": [2, 1, 1]}},
            { "blockType": "engine:air", "region": { "min": [-1, 0, 1], "size": [3, 3, 2]}}
        ]
    }
}
```

#### Copy underground condition button
This copies the spawn condition JSON needed to ensure that the template can only be spawned underground
into the system clipboard (to see it, just paste it into your preferred text editor).

Example:
```json
    "CheckBlockRegionCondition" : {
        "checksToPerform": [
            {"condition": "StructureTemplates:IsGroundLike", "region" :{"min": [-1, 0, 0], "size": [3, 4, 3]}}
        ]
    },
```

#### Create Structure Spawner button
Clicking on this button will place a spawner for the template in your inventory.

#### Create Structure Template Item button
Clicking on this button will place a clone of this template item in your inventory.

### Record block addition checkbox
Enabling this will cause blocks to be added to the structure template whenever you add
them into the world.

### Record block removal checkbox
Enabling this will cause air blocks to be added to the structure template whenever you
destroy blocks in the destroyed block's place.

#### Next: [Building the template](Create-Template-Build)