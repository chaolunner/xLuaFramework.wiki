Setup XLua
---

- **[Install XLua](https://github.com/Tencent/xLua)**

  Here are a few directories you need to keep:

  [[https://github.com/chaolunner/LuaFramework/wiki/images/xlua-module.png]]

  [[https://github.com/chaolunner/LuaFramework/wiki/images/xlua-tools.png]]

- **[Configure XLua](https://github.com/Tencent/xLua/blob/master/Assets/XLua/Doc/configure.md)**

  The **LuaConfigure** editor class in **LuaFramework** has helped us do most of the work.

  It will auto setup [Hotfix], [LuaCallCSharp], [CSharpCallLua] and [BlackList].

- **[Hotfix Manual](https://github.com/Tencent/xLua/blob/master/Assets/XLua/Doc/hotfix.md)**

  - Enable this feature

    Add **HOTFIX_ENABLE** define, (At File > Build Setting > Scripting Define Symbols). This define need to be set up separately in the Editor or each mobile Platform! If use auto building, it's important to note that define set with API in the code are not valid and need to be set in the Editor.

    (We suggested that business code should be developed without enable HOTFIX_ENABLE, only enable when building mobile version or developing patches under compiler)

    [[https://github.com/chaolunner/LuaFramework/wiki/images/xlua-hotfix-scripting-define-symbols.png]]

  - Run XLua > Generate Code

  - Inject Hotfix, this step will take place automatically when you do a build. Developing patches in the Editor requires manual execution **XLua > Hotfix Inject In Editor**, it won't succeed until console output **hotfix inject finish!** or **had injected!**. Otherwise, an error message will be printed.

    If **hotfix injection finish!** or **had injected!** has been printed, call xlua.hotfix() still reports errors similar to `xlua.access, no field __Hitfix0_Update`, either the class is not configured to the Hotfix list, or after the injection is successful, triggers compilation again, and override the injection results.

    [[https://github.com/chaolunner/LuaFramework/wiki/images/xlua-hotfix.png]]

Setup Lua Framework
---

**LuaInstaller** is the entrance to the whole framework.

LuaInstaller will work automatically when you put its prefab in the `Resources/Installers/` directory.

Other Lua scripts should be placed in the **AB_Resources** directory and used with the [AssetBundle](https://github.com/chaolunner/UnityFramework/wiki/AssetBundles) module of the [UnityFramework](https://github.com/chaolunner/UnityFramework). After all, you use Lua for hot updates.

Here is the basic Lua scripts structure:

[[https://github.com/chaolunner/LuaFramework/wiki/images/lua-structure.png]]

- **LuaCore**

  Place the most core and basic Lua scripts of the whole framework. It will be downloaded first, you can put some global scripts and loading related scripts in it.

  - **Scripts**

    Core and basic Lua scripts, most of them will be loaded at first, globally, and will not be destroyed, and are globally unique.

    - **Core.lua.txt**

      Define some global classes and methods.

    - **StringExtensions.lua.txt**

      For extension of string class, imitate Csharp.

    - **LuaInstaller.lua**

      Csharp script LuaInstaller call Lua, arrange how other common Lua scripts are loaded and unloaded.

    - **LuaSystems.lua**

      Create a ECS system use Lua scripts.

    - **ABDownloadProgressSystem.lua**

      A Lua System for displaying download asset bundles progress in loading scene.

  - **Preferences**

    Configure when, where and how Lua scripts in the **Scripts** directory in the same directory are loaded.

    - **Global.lua.txt**

      All the scripts in it will be loaded at the beginning.

    - **Loading.lua.txt**

      All the scripts in it will be loaded when Loading scene loaded, and destroyed when the Loading scene unloaded.

- **Lua**

  Place the common Lua scripts. Most of the business code can be put here.

  - **Scripts**

    Common Lua scripts, most of them will be loaded when relevant scenes are loaded and destroyed when relevant scenes are unloaded.

  - **Preferences**

    Configure when, where and how Lua scripts in the **Scripts** directory in the same directory are loaded.

    - **Scenes.lua.txt**

      <u>A Lua script in its directory of the same level is valid only if it is written into it.</u>

    - **Tutorial.lua.txt**

      All the scripts in it will be loaded when a scene named Tutorial or whose name contains Tutorial is loaded, and destroyed when the scene unloaded.
