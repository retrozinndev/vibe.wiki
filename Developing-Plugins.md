To make plugins for the Vibe music player, you can use the example base project [retrozinndev/vibe-plugin], which explains how to use the [retrozinndev/libvibe] library to develop your plugin and compile it.

### Cloning the example
The example plugin is a template repository, meaning you can just create a new repo 
using the template as a start.
Just go to the [retrozinndev/vibe-plugin] repo and click in the "Use this template" 
green button on the top and create your repo from there.

Or, you can just clone it using git and change the remote manually:
```zsh
git clone https://github.com/retrozinndev/vibe-plugin.git
```

Then, in the example plugin directory, run:
```zsh
pnpm install ; pnpm types
```
to install all the dependencies.

### Learning
You can take a look at the [libvibe documentation](not ready yet) or just follow the same structure you see in the example code(`src/plugin.ts`). Classes, Properties and Methods all have in-code documentation(JSDoc) explaining what they're meant for, so most times you can just go and start coding without changing apps the whole time.

### Updating build information
During the build process(bundling), the script automatically replaces the variables `VIBE_PLUGIN_VERSION` to the version specified in the plugin's `package.json` file and `GRESOURCES_FILE` to the respective [GResource](#storing-data) file directory(can be specified in the build command, see `pnpm build -h` or `bash scripts/build.sh -h`).

### Storing data
GResources can be used to store icons, images and extra data that is not code in a secure and compressed way. You can take a look in the libvibe docs' Plugin page to learn more on how to use this feature(not done yet).


<!-- repository references -->
[retrozinndev/vibe-plugin]: https://github.com/retrozinndev/vibe-plugin
[retrozinndev/libvibe]: https://github.com/retrozinndev/libvibe
[libvibe documentation]: https://github.com/retrozinndev/libvibe/wiki