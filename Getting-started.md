# Basic setup
Install the jar from the [latest github release](https://github.com/TheEpicBlock/PolyMc/releases/latest) (or use the [experimental build](https://theepicblock.nl/builds)). And put it in your mods folder. Make sure you're using the [Fabric modloader](https://fabricmc.net/wiki/install#server)

## Installing the resourcepack
The resourcepack is absolutely needed to give correct visuals on the client. PolyMc can automatically generate the resourcepack, but it's up to you to distribute it to your players.

Run the `/polymc gen_resource` command and the resourcepack should appear in the `resource` folder. It will be in the same level as the config folder. You'll need to add a [mcmeta](https://minecraft.gamepedia.com/Tutorials/Creating_a_resource_pack#Creating_an_MCMETA_file) to complete the resourcepack.
You can then copy it into your local resourcepack folder. Or you can host it and link it in your server.properties.  
Don't forget to check the [mod compat](./ModCompat) page if you're experiencing compatibility issues.

## Support
For support, check the #PolyMc channel on the FS-SF discord or open an issue on Github.  
<a href="https://discord.gg/hbp9Gv2">![discord](https://img.shields.io/badge/Fabric_server--side_development-PolyMc-7289DA?logo=discord&logoColor=white&style=flat-square)</a> <a href="https://github.com/TheEpicBlock/PolyMc/issues/new/choose">![New issue](https://img.shields.io/github/issues-raw/TheEpicBlock/PolyMc?color=succes&logo=github&style=flat-square)</a>