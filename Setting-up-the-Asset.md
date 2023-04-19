This page is about the first steps to add the asset to your project.

# Collision Profile

In order to use gears, a new collision profile should be created. This will be used by gears to efficiently check what other gears are around it, without interfering with any other types of collision.
To do this, head into

project settings -> Engine -> Collision

And into object channels, add a new channel called "Gear" with default response as ignore. 
