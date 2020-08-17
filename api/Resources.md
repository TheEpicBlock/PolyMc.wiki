# Resources and Resourcepacks
Resourcepacks are essential to PolyMc. That's why PolyMc includes a lot of helper methods for working with them.

## Hooks
There are 2 places for your mod to add resources. There is the one included in all Polys. They are meant to register any content specific to that Poly. You can also register resources in the PolyMc entrypoint. It's meant for any resources that don't belong to any specific polyable.

In both of those hooks you'll get passed on a `ResourcePackMaker`. That is the class where you'll be adding all your resources too.

## ResourcePackMaker
The ResourcePackMaker has, in general, 3 types of methods. getX, hasX and copyX. 
`getX`  provides a way to directly access a resource from a mod. This can be used to get the names of models from a blockstate file. To then use in the new blockstate file, for example.  
`hasX`  can check if a resource exists.
`copyX` gets the resource and pastes it directly into the new resourcepack.
```
getFile ----> getAsset

                         +------> copyTexture
                         |
copyFile ----> copyAsset -------> copyModel -------> copyItemModel
         |
         |
         +---> importArtificePack

checkFile --> checkAsset

```
An overview of classes in the `ResourcePackMaker`
