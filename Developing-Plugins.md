To make plugins for the Vibe music player, you can use the example base project [retrozinndev/vibe-plugin], 
which explains how to use the [retrozinndev/libvibe] library to develop your plugin and compile it.

### Development dependencies
You will need to have `gjs`([GnomeJS](https://gitlab.gnome.org/GNOME/gjs)), 
Vibe(of course) and `bun`([website](https://bun.com/)) installed before starting to develop.

### Cloning the example
The example plugin is a template repository, meaning you can just create a new repo 
using the template as a start.
Just go to the [retrozinndev/vibe-plugin] repo and click in the "Use this template" 
green button on the top and create your repo from there.

Or, you can just clone it using git and change the remote manually:
```zsh
git clone https://github.com/retrozinndev/vibe-plugin.git
```

Then, in the plugin project directory, run:
```zsh
bun install ; bun types
```
to install all of the dependencies and generate GIR types, for autocompletion.

### Learning
You can take a look at the [libvibe documentation](not ready yet) or just follow the same structure you see in the built-in [local plugin] code(`src/plugin.ts`).

Classes, properties and methods all have in-code documentation(JSDoc) explaining what they're used for/what they do, so most of the times you can learn how to do something just by searching around methods with code auto-completion.

### Updating build information
During the build process(bundling), the script automatically replaces the variables `VIBE_PLUGIN_VERSION` to the version specified in the plugin's `package.json` file and `GRESOURCE` to the respective [GResource](#storing-data) file directory(can be specified in the build command, see `bun run build -h`).

### Storing data
GResources can be used to bundle icons, images and extra data in a single `.gresource` file. You can take a look in the libvibe docs' Plugin page to learn more on how to use this feature(not done yet).


<!-- repository references -->
[local plugin]: https://github.com/retrozinndev/vibe-plugin-local
[retrozinndev/vibe-plugin]: https://github.com/retrozinndev/vibe-plugin
[retrozinndev/libvibe]: https://github.com/retrozinndev/libvibe
[libvibe documentation]: https://github.com/retrozinndev/libvibe/wiki