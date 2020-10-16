# The PolyMc api
PolyMc will try its best to convert modded items, blocks, etc into things the client can understand. But it can't account for every edge case. That is what the PolyMc api is for. It will allow you to use utilities in PolyMc to implement your mod's unique features in a vanilla compatible way.
*The PolyMc api is not needed for vanilla compatibility, but the PolyMc api can help improving it*

For any questions, you can reach me in the #PolyMc channel in the badge below or ping TheEpicBlock_TEB#0452 on the main fabric discord.  
<a href="https://discord.gg/hbp9Gv2">![discord](https://img.shields.io/badge/Fabric_server--side_development-PolyMc-7289DA?logo=discord&logoColor=white&style=flat-square)</a>

## Polys
PolyMc is based on polys. Polys define how a block, item or other thing should be translated into something a vanilla client can understand. Anything that can be polyd will be referred to as a polyable.

## Getting set up
Firstly you'll need to import the Api from Jitpack. `VERSION` is the version of PolyMc you need.  
<a href="https://github.com/TheEpicBlock/PolyMc/releases/">![latest release](https://img.shields.io/github/v/release/TheEpicBlock/PolyMc?style=flat-square&label=latest%20release)</a>   
```gradle
repositories {
    maven { url 'https://jitpack.io' }
}

dependencies {
    modImplementation "com.github.TheEpicBlock:PolyMc:VERSION"
}
```
Then register to the PolyMc entrypoint in the `fabric.mod.json`.
```json
  "entrypoints": {
    "polymc": [
      "io.github.theepicblock.ExampleEntrypoint"
    ]
  }
```
Optionally, you can also list PolyMc as a dependency if it's absolutely needed for your mod to function. This will cause a hard failure if PolyMc isn't present. Replace `depends` with `recommends` for a soft failure. [See](https://fabricmc.net/wiki/documentation:fabric_mod_json_spec)
```json
  "depends": {
    "polymc": ">=2.3.0"
  },
```

PolyMc currently provides 2 hooks in the entrypoint. One is to [register polys](../Registering-Polys) and one is to register mod specific resources. 