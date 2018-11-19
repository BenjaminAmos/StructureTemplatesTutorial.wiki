The wall replacer tool allows you to replace a wall with a certain block.

### Getting the tool
To obtain the wall replacer, first obtain a toolbox by opening the console using the "\`" key and enter the command `give toolbox`.
Then use the toolbox (right-click when it is in your hand) to open the toolbox UI.

To obtain the wall replacer, open the "Structure Template Tools" sub-tree and select the "StructureTemplates:wallreplacer" item. Then press the "Get-Item" button and the wall replacer should be added to your inventory. 

![An image of the build tools dropdown, showing the StructureTemplateOrigin, structureTemplateGenerator, StructurePlaceholder and wallReplacer tools.](Images/ToolboxUI-Tools.PNG)

### Using the tool
To use the tool, first equip it in your hand. Then approach the wall which you want to replace. Once you are close enough, the a green outline should be show around the wall, like below.

In this case, we will create a brick wall with 9 bricks. To obtain the bricks, open the console (using the "\`" key) and enter the command `give brick 9`.
Then, build a brick wall like the one below.

![An image of a brick wall surrounded by a (almost invisible) green line](Images/WallReplacer-Item.PNG)

Approach the wall until a green outline is visible.
Once that outline is visible, right-click with the tool (on the wall). A UI screen should pop-up like the one below.

![An image of a UI screen ](Images/WallReplacer-UI.PNG)

It should contain two dropdown elements, one for the thing to replace (usually the wall itself) and the thing to replace it with.
For the "replace" dropdown, there are three options:
1. WALL: This is means that the wall itself (the blocks residing within the green border) is replaced with the specified block.
2. AIR_INFRONT_OF_WALL: This is mostly self-explanitory, as it replaces all the air blocks in front of the wall with the specified block.
3. WALL_WITH_BORDER: This replaces all the blocks in the wall, as well as all the blocks surrounding it within a 1-block radius, with the specified block.

For the "with" dropdown, you can select a block to replace the wall with from the list provided (of all blocks).

In this case, the brick wall will be replaced with dirt, as shown by the next two images.

![An image of a UI screen showing how a brick wall will be replaced with a dirt one](Images/WallReplacer-UI-Sample.PNG)

![An image of a brick wall that has been replaced with dirt blocks](Images/WallReplacer-Sample.PNG)

#### Next: [Placing structure templates](Place-Template)