To make plugins for the Vibe music player, you can use the example base project [retrozinndev/vibe-plugin], which explains how to use the [retrozinndev/libvibe] library to develop your plugin and compile it.

### Cloning the example
You need `--recurse-submodules`, so the library comes together with it:
```zsh
git clone https://github.com/retrozinndev/libvibe.git
```

Didn't use the flag to clone it? You can run inside the repository:
```zsh
git submodule init && git submodule update
```
to get the submodules installed.

### Learning
You can take look at the [libvibe documentation] or just follow the same structure you see in the example code(`src/plugin.ts`). Classes, Properties and Methods all have in-code documentation(JSDoc) explaining what they're meant for, so most times you can just go and start coding without changing windows the whole time.

### Updating build information
During the build process(bundling), the script automatically replaces the variables `VIBE_PLUGIN_VERSION` to the version specified in the plugin's `package.json` file and `GRESOURCES_FILE` to the respective [GResource](#storing-data) file directory(can be specified in the build command, see `pnpm build -h` or `bash scripts/build.sh -h`).

### Storing data
GResources can be used to store icons, images and extra data that is not code in a secure and compressed way. You can take a look in the libvibe docs' Plugin page to learn more on how to use this feature(not done yet).


<!-- repository references -->
[retrozinndev/vibe-plugin]: https://github.com/retrozinndev/vibe-plugin
[retrozinndev/libvibe]: https://github.com/retrozinndev/libvibe
[libvibe documentation]: https://github.com/retrozinndev/libvibe/wiki