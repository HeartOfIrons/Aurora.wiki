### Information
This page represents Functions, Libraries, and other utilities given by executors or scripts. If you were redirected here, it was probably to explain something or further enhance. This Wiki page is updated periodically with the most up-to-date information about each item.

### Unsupported
The "Unsupported" factor of each Function, Library, et cetera gives the Executor or ENVironment what is not allowed and/or usable. If your Executor is unsupported, it means scripts that are using it won't work for you and will either error or be caught by `if` statements. If the environment you're coding in or you're running your script in is unsupported, try running it in a different environment instead, like the Server -- or a LoadString.

### Functions
> ### hookmetamethod: callback | None
> **Unsupported** | **Server**, _JJSploit_ (?), _Solara_ (?)

> **About** | HookMetaMethod (hookMetaMethod) is used for debugging, exploitation, or interception of what happens when a property or method is called.
> > As part of **Hooking Functions** & **Meta Methods**

> > **"hookmetamethod" Meta Methods:**
> - __index: Table indexing (i.e., `local value = table[key]`)
> - __newindex: Controls assignment (i.e., `table[key] = value`)
> - __namecall: Intercepts Method Calls (i.e., `object:Method(...)`)

> ### setclipboard: nil
> **Unsupported** | **Server**

> **About** | SetClipboard (setClipboard) is used for copying data, such as text or links, to the system clipboard.
> > As part of **Utilities**

> > **"setclipboard"** arguments:
> - DATA: STRING - A string to copy to the User. I.e., "Hello, World!" will copy and be pastable.

> ### isluau: boolean
> **Unsupported** | **None**

> **About** | IsLuaU (isLuau) checks if the current environment is running on LuaU, a modified version of Lua 5.1.

> **Warning** | This function is deprecated due to always returning `true` (since there is no non-LuaU env anymore). Do not use this in your future work.
> > As part of **Sanity**

> ### setfflag: nil
> **Unsupported** | **Server**

> **About** | SetFFlag (setFFlag) changes the given `string` (assuming a FastFlag) to the `value`.

> **Info** | SetFFlag must be run BEFORE Roblox fully loads. Auto execution is recommended.
> > As part of **Fast Flags**

> ### getgenv: {}
> **Unsupported** | **Unknown**

> **About** | GetGEnv (getGEnv) Returns the Global Environment (GEnv) table applied to each script. It allows scripts to share global variables and functions.
> > As part of **Env Access**

