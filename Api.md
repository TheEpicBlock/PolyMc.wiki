# The PolyMc api
PolyMc will try its best to convert modded items, blocks, etc into things the client can understand. But it can't account for every edge case. That is what the PolyMc api is for. It will allow you to use utilities in PolyMc to implement your mod's unique features in a vanilla compatible way.
*The PolyMc api is not needed for vanilla compatibility, but the PolyMc api can help improving it*

## Polys
PolyMc is based on polys. Polys define how a block, item or other thing should be translated into something a vanilla client can understand. Anything that can be polyd will be referred to as a polyable.

## Getting set up
Firstly you'll need to import the Api from Jitpack:
```
Need to put instructions here
```

Then you need to make an entrypoint in your `fabric.mod.json`.
```
Example coming here
```

PolyMc currently provides 2 hooks in the entrypoint. One is to register polys and one is to register mod specific resources. 

## Registering Polys
PolyMc is based on the PolyMap, which contains all the different Polys for all the Polyables. The Map is made from the data in the `insert name here`. The `insert name here` is what you're provided in the PolyMc entrypoint and is also what you use to register polys. Besides that the `insert name here` also stores some helper classes. The `Custommodeldata thingy` for example. They are here to help aid compatibility, by making sure a custommodeldata value isn't used twice for example.

You can look in the `insert name here` class to see all the methods it has available. 