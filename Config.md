# PolyMc config
PolyMc provides a config in `config/polymc.json`.
The default config can be found [here](https://github.com/TheEpicBlock/PolyMc/blob/master/src/main/resources/defaultconfig.json)

- [Disabled mixins](#disabled-mixins)
- [Resourcepack generation settings](#resourcepack)
- [Miscellaneous settings](#misc)

## Disabled mixins
The primary way to configure PolyMc is to disable mixins. This is similar to Lithiums config. Just put the string of the mixin in the [`disabledMixins`](https://github.com/TheEpicBlock/PolyMc/blob/master/src/main/resources/defaultconfig.json#L2) list to disable the mixin.  
Here is a list of all mixins and what they do:  
#### `CustomPacketDisabler`
This mixin checks all plugin channel packets and checks if it's in the vanilla namespace. If it isn't, it will block it. The custom packets aren't harmful, but they increase bandwidth usage and spam the clients console. This mixin is disabled by default as it can cause issues with certain mods that communicate with a client mod. A mod that instructs the client to disable a certain feature for example.
#### `FabricRegistrySyncDisabler`
Fabric has a system in place to prevent Fabric clients from joining if the registries don't match. This is normally useful, as you wouldn't want to join a server if you don't have the needed blocks. But with PolyMc it doesn't really matter if you have the mods needed for the blocks. So this patch disables the Fabric Registry Sync so Fabric clients can join normally.
#### `FabricRemapDisabler`
Fabric remaps the registries to preserve some ids. This can however cause issues with vanilla ids being moved. This patch removes the remapping completely to prevent issues.
#### `ServerParticlePatch`
This allows code that usually only runs clientside create particles when run serverside as well. This mixin is automatically disabled if processSyncedBlockEventServerSide is empty. See also: [`block.ProcessSyncedBlockEventServerSideImplementation`](#blockprocesssyncedblockeventserversideimplementation).
#### `ServerStartMixin`
This is polymc's hook into the start of the minecraft server. It is used to generate the poly map. *Do not disable this.* It will cause polymc to completely break down. This mixin shouldn't cause any compatibility issues.
#### `TagSyncronizePatch`
This patch prevents modded blocks/items from appearing in tags when they are synchronised to the client. The client will replace any ids it doesn't recognize with `minecraft:air`. This can cause issues. For example: a mod places a block in the swimmable tag. It get's replaced with air and the client now thinks it can swim in air.
#### `block.BlockBreakingPatch`
Because the client thinks it's holding a stick it might take very long to break a block. This patch prevents the client from taking too long.
#### `block.BlockPolyImplementation`
This is the actual hook that swaps the serverside block with the clientside one right before it gets sent to the client. Disabling this will result in no blocks being replaced. Used in combination with `blocks.PaletteBlockPolyImplementation`.
#### `block.PaletteBlockPolyImplementation`
This is the hook that replaces serverside blocks with their clientside one when the chunk is first sent.
#### `block.ProcessSyncedBlockEventServerSideImplementation`
Implementation for the [processSyncedBlockEventServerSide](#processSyncedBlockEventServerSide) config. This mixin is automatically disabled if processSyncedBlockEventServerSide is empty. See also: [`ServerParticlePatch`](#serverparticlepatch).
#### `item.CreativeModeHotfix`
Due to the way minecraft handles moving items in the inventory in creative, the server can accidentally confuse the serverside item with the clientside item. This causes the serverside item to be replaced with the clientside item. This still looks the same, but you'll notice the item has the properties of the clientside item instead of the serverside one. This hotfix attempts to fix some of those issues, making it less likely to happen.
#### `item.CustomRecipeFix`
Minecraft syncs the entire recipe library when the client joins. With mods, this recipe list can contain modded recipe types. This fix prevents those modded recipe types from being sent.
#### `item.ItemPolyImplementation`
This is the actual hook that swaps the serverside item with the clientside one right before it gets sent to the client. Disabling this will result in no items being replaced.
#### `item.InventoryDesyncPatch`
Minecraft checks to see if the inventories are out of sync. When it's out of sync it'll resend the entire inventory. But when using PolyMC a desync is usually intentional. This patch checks if the desync is a good desync or a bad desync. If it's a good desync it won't resend the inventory since everything is fine.
## resourcepack
Settings related to the generation of resourcepacks
#### `advancedDiscovery`
When enabled all assets of all mods get copied to a temporary file first. If you're having issues with PolyMc not being able to find assets try enabling this.
## misc
#### `processSyncedBlockEventServerSide`
The server can send a block event packet to a client. This instructs the client to execute an event on that location. This is used for example with note blocks to make the sound and spawn the particle.  
This config has a list of blocks in the `namespace:block` format. The block event for those block will be executed on the server instead of the client. The results of this will vary per block. (The block event is specified in the `Block#onSyncedBlockEvent`)