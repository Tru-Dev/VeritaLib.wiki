To get started with VeritaLib, you first need to run it through the preprocessor. This can be accomplished using the batch files that VeritaLib provides.
(if you just want VeritaLib in your project, you may run `build.bat`)

Once you have run VeritaLib through the preprocessor, you may copy the files in the build folder to your own project tree.
Make sure to also copy over the LuaSTG executables over to your project root.

Now, make a file called `main.lua` in the `src` folder you copied over.  
You need to have this line at the very top, before requiring any VeritaLib components:
```lua
lstg.DoFile("src/loader.lua")
```

VeritaLib requires a scene to be set before full initialization is complete. Scenes manage global state and resources.  
Here's a basic scene (put this in your `main.lua`, below `lstg.DoFile`):
```lua
local vlib = require("VeritaLib")
local Scene = vlib.Core.Scene

local scene_hello = Scene.New {
    init = function(self)
        lstg.LoadTTF("Arial", "C:/Windows/Fonts/arial.ttf", 64, 64)
    end,
    render = function(self)
        lstg.RenderClear(lstg.Color(0xFF222222))
        lstg.RenderTTF(
            "Arial", "Hello, World!",
            vlib.screen.width / 2, vlib.screen.width / 2,
            vlib.screen.height / 2, vlib.screen.height / 2,
            5, lstg.Color(0xFFFFFFFF), 2
        )
    end
}

Scene.Set(scene_hello)
```

You should see a gray screen with the text "Hello, World!".
