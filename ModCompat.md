## This wiki is deprecated
This page doesn't exist anymore. You can find the new wiki [here](https://theepicblock.github.io/PolyMc/))

# Mod Compatibility
This page describes what mods PolyMc is compatible with and which not.
## Artifice
Artifice is a library to generate resources at runtime. PolyMc provides support for Artifice but with some caveats.  

Firstly, [`advanced discovery`](https://github.com/TheEpicBlock/PolyMc/wiki/Config#advanceddiscovery) must be turned on.  

Secondly, you must generate the resourcepack in a single player world. You can still use PolyMc on a dedicated server *but* the resourcepack must be made on a client in order for PolyMc to automatically detect the virtual resourcepacks.  
There are exceptions to this, mods that use Artifice can choose to implement the PolyMc api. In that case, the resourcepack can also be generated on the server. In general the advise is to try on a server first, if that doesn't work you should try running the mods on a client.
