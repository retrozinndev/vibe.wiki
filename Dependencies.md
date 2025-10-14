All the libraries you need before using the Vibe app.

- `gobject-introspection`
- `glib2`; `glib2-devel`
- `gstreamer`; `gst-plugins-base`; `gstreamer-plugins` (there are also [optional plugins](#optionals))
- `gjs`

### Optionals
For more media compatibility, you may install extra gstreamer plugins. 
> [!note]
> Some of them can be closed source(`gst-plugins-bad` and `gst-plugins-ugly`).

- `gst-plugins-good`
- `gst-plugins-bad`
- `gst-plugins-ugly`

### "Compile"-time dependency
- `esbuild`(globally installed through a node pm or via your system's package manager)