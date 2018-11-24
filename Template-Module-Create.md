### Objective
This objective of this page is to create a module that spawns a shelter over the player
when they spawn for the first time.

### Requirements
It would be useful to be aware of the [Structure Templates API](Template-Module-API).

You should have downloaded and set-up Terasology from source, according
to the instructions in the [Preparing an Engine Workspace](https://github.com/MovingBlocks/Terasology/wiki/Preparing-an-Engine-Workspace)
document.

### Creating the module
#### Creating an empty module
Open a command line in the root directory of the workspace (usually the "Terasology" directory).
Enter the command `groovyw module create StructureTemplatesTutorial`. This should
create an empty module in the "modules" directory of the root directory, in the "StructureTemplatesTutorial" folder.

Now, run the `gradlew` command in the root directory to populate the empty module with
the standard structure.

#### Adding the shelter structure
#### Creating the directory structure
Inside the module directory ("modules/StructureTemplatesTutorial"), create a new
directory in the "assets/prefabs" folder called "structures". Inside that folder, create
a new folder called "shelter". This folder will contain all the prefabs needed for the
shelter template. Inside the "shelter" folder, create a new folder called "types". This
will contain the shelter type used to find the shelter template.

#### Adding the prefabs
Inside the module directory, a new file, called "cubeShelter.prefab", should be created in the "assets/prfabs/structures/shelter/" directory,
containing the JSON below:
```json
{
    "StructureTemplate": {
        "type": "StructureTemplatesTutorial:basicShelter"
    },
    "SpawnBlockRegions": {
        "regionsToFill": [
            { "blockType": "Core:torch.FRONT", "region": { "min": [-2, 1, -1], "size": [1, 1, 1]}},
            { "blockType": "Core:torch.FRONT", "region": { "min": [2, 1, -1], "size": [1, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 3, -1], "size": [5, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 0, 0], "size": [1, 3, 2]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 3, 0], "size": [2, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-1, 4, 0], "size": [3, 1, 2]}},
            { "blockType": "core:Plank", "region": { "min": [1, 3, 0], "size": [2, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [2, 0, 0], "size": [1, 3, 2]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 3, 1], "size": [5, 1, 1]}},
            { "blockType": "core:Plank", "region": { "min": [-2, 0, 2], "size": [5, 4, 1]}},
            { "blockType": "engine:air", "region": { "min": [-2, 0, -1], "size": [5, 1, 1]}},
            { "blockType": "engine:air", "region": { "min": [-2, 2, -1], "size": [5, 1, 1]}},
            { "blockType": "engine:air", "region": { "min": [-2, 4, -1], "size": [5, 1, 1]}},
            { "blockType": "engine:air", "region": { "min": [-1, 1, -1], "size": [3, 1, 1]}},
            { "blockType": "engine:air", "region": { "min": [-2, 4, 0], "size": [1, 1, 2]}},
            { "blockType": "engine:air", "region": { "min": [-1, 0, 0], "size": [3, 3, 2]}},
            { "blockType": "engine:air", "region": { "min": [0, 3, 0], "size": [1, 1, 1]}},
            { "blockType": "engine:air", "region": { "min": [2, 4, 0], "size": [1, 1, 2]}},
            { "blockType": "engine:air", "region": { "min": [-2, 4, 2], "size": [5, 1, 1]}},
            { "blockType": "engine:air", "region": { "min": [-2, 0, 3], "size": [5, 5, 1]}}
        ]
    },

    "SpawnStructureAction": {}
}
```

This is the structure prefab for the actual shelter structure. It should be identical
to the structure created in the [Building the template](Create-Template-Build) section.

Next, another file should be created in the "assets/prefabs/structures/shelter/types" directory,
called "basicShelter.prefab". It should contain the following JSON:
```json
{
    "StructureTemplateType": {},
    "DisplayName": {
        "name": "Basic Shelter",
        "description": "A basic shelter."
    }
}
```

Afterwards, your directory structure should contain all the files and folders in the
diagram below:
```
Terasology (root directory)
|---modules
| |---StructureTemplatesTutorial
| |   |---assets
| |   |   |---prefabs
| |   |   |   |---structures
| |   |   |   |   |---shelter
| |   |   |   |   |   |---cubeShelter.prefab
| |   |   |   |   |   |---types
| |   |   |   |   |   |   |---basicShelter.prefab
```

#### Writing the template spawn system
##### The SpawnShelterSystem class
Create a new file in the module directory, in the
"src/main/java/org/terasology/structureTemplatesTutorial/systems" directory, called "SpawnShelterSystem.java".

Insert the contents below:
```java
package org.terasology.structureTemplatesTutorial.systems;

import org.terasology.entitySystem.systems.BaseComponentSystem;
import org.terasology.entitySystem.systems.RegisterSystem;

@RegisterSystem
public class SpawnShelterSystem extends BaseComponentSystem {
}
```

This is the basic structure for a system. Systems control elements of the game and can
send and respond to events. They typically control entities, using their components.

##### Constants

To spawn the structure, there are three thing that we need: the structure name, the
structure template provider and the location to spawn the structure at.

The structure name and the structure location should remain constant, so we can
represent then as constant values. Insert the follow variables just inside the ```SpawnShelterSystem```
class:

```java
private static final String SHELTER_TEMPLATE_TYPE = "StructureTemplatesTutorial:basicShelter";
private static final int HEIGHT_OFFSET = 1;
```

The constant ```SHELTER_TEMPLATE_TYPE``` represents the name of the prefab type of our
shelter.

The constant ```HEIGHT_OFFSET``` represents the offset in the y-axis to subtract from
the player's spawn position (as the player is two blocks-tall). It should always be 1,
as otherwise the structure would be placed hovering one block above the ground.

##### The structure template provider
To obtain the structure template provider, we can use the ```@In``` annotation.
Insert the following code into the ```SpawnShelterSystem``` class just below our
constants:

```java
@In
private StructureTemplateProvider templateProvider;
```

The Terasology engine should set ```templateProvider``` to the correct value at runtime.

##### Spawning the template

This system will spawn a shelter over the player, so it needs to run when the player
is spawned initially. As such, it will opt-in to recieving the ```OnPlayerSpawnedEvent```,
which is issued when the player is spawned for the first time after the world has been generated
(although not when the world is loaded again).

To do this, insert the method below into the ```SpawnShelterSystem``` class:
```java
@ReceiveEvent
public void onPlayerSpawn(OnPlayerSpawnedEvent event, EntityRef character) {
    EntityRef template = templateProvider.getRandomTemplateOfType(SHELTER_TEMPLATE_TYPE);
    if (template == null) {
        return;
    }
    Vector3f location = character.getComponent(LocationComponent.class).getWorldPosition();
    template.send(new SpawnStructureEvent(
        BlockRegionTransform.createMovingThenRotating(
            new Vector3i(0, location.y - HEIGHT_OFFSET, 0),
            Side.FRONT, Side.FRONT)
        )
    );
}
```

The ```RecieveEvent``` annotation tells the Terasology engine that this method should
be invoked when an event of a particular type is issued. The type of the first parameter
should tell the engine what event type to look for.

The ```onPlayerSpawn``` method attempts to obtain an instance of a shelter template
and spawns it at the player's position. If it cannot find the template, then it does nothing.
Once it has found the template, it obtains the player's position via the
```LocationComponent``` on the player entity. This position is then applied to an
offset (1 in the y-axis) to get the spawn position. The template is then sent a
```SpawnStructureEvent```, which causes it to be spawned at the specified location
and orientation.

### Testing the module
#### Create a new world
Run Terasology from your workspace and create a new game in single-player mode. Call
the game "ShelterTest". Now, click on the "Advanced" button to add the module to the
new game. Select the "StructureTemplatesTutorial" module and press the "Activate" button.
Press "Play" to start the game.

#### Checking that the shelter has spawned
Once you have spawed, you should notice a wooden shelter around the player.

![An image of a wooden shelter over the spawnpoint](Images/Template-Module-Create-Final.png)