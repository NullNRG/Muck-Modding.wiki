This guide details links and instructions to setup Visual Studio 2019 and the Muck Modding Template<br>
<br>
**Requirements & initial installation:**<br>
* [Visual Studio 2019: Community edition](https://visualstudio.microsoft.com/vs/community/)
* * [Installing Visual Studio 2019](https://docs.microsoft.com/en-us/visualstudio/install/install-visual-studio?view=vs-2019)
* [BepInEx for Muck](https://muck.thunderstore.io/package/BepInEx/BepInExPack_Muck/)
* * [Installing BepInEx](https://github.com/NullNRG/Muck-Modding/wiki/Installing-BepInEx)
* [Bepinex-Publicizer 1.0.1](https://github.com/MrPurple6411/Bepinex-Tools/releases/download/1.0.1-Publicizer/Bepinex-Publicizer.zip) BepInEx plugin
* * Installing Plugins, you move the contents ( usually a .dll, or a folder containing the .dll plugins ), into the Muck/BepInEx/Plugins/ directory
* [Muck-BepInEx-ModTemplate](https://github.com/NullNRG/Muck-BepInEx-ModTemplate)
* * [Installing the Muck Modding Template](https://github.com/NullNRG/Muck-BepInEx-ModTemplate/blob/main/README.md)
<br>


***
<br>
**Important notes:**<br>
To get the publicized assemblies, make sure you have the Bepinex-Publicizer plugin installed in the Muck/BepInEx/plugins/ directory.<br>
Then run the game at least once to generate the publicized assemblies. ( the template will complain about missing references if you don't )<br>
The publicized assemblies will be located in /Muck/Muck_Data/managed/publicized_assemblies/ <br>