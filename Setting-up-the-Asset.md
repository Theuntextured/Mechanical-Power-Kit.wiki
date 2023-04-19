This page is about the first steps to add the asset to your project.

# Collision Profile

In order to use gears, a new collision profile should be created. This will be used by gears to efficiently check what other gears are around it, without interfering with any other types of collision.
To do this, head into

project settings -> Engine -> Collision

And into object channels, add a new channel called "Gear" with default response as ignore. 

![image](https://user-images.githubusercontent.com/69459631/233044312-b3b1e5b5-3cb1-43c6-934d-14bdb5537c63.png)

# Migrating content

Once the previous step has been completed, the content can be migrated. 

For the purpose of this documentation, I will use the project which is shipped with the asset.

To make sure that the collision settings have been configured correctly, open the blueprint "BP_GearBase" (located in MechanicalPowerKit/MechanicalPowerKit/Blueprints) and select the static mesh component called "GearFinder". Check the collision settings, and make sure that it is set up as follows, and if not, you should change it this way:

![image](https://user-images.githubusercontent.com/69459631/233045458-7b3e87e9-d449-4eac-8fc8-8ea5cfe67234.png)

Once this step is completed, you are fully set to use the asset.