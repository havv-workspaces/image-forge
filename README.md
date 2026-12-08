# image-forge

Free in-browser image converter. Images never leave your device. We never store or log IP addresses.

This repository only groups the two projects as Git submodules, with the same layout as the owner's workspace. The code lives in the submodule repositories:

| Path | Repository | What it is |
|---|---|---|
| `rust/apps/image-forge` | [havv-workspaces/rust-image-forge](https://github.com/havv-workspaces/rust-image-forge) | Rust core (decode, colour management, resize, encode), WebAssembly bindings, and the Cloudflare Worker for anonymous format counters |
| `react/apps/image-forge` | [havv-workspaces/react-image-forge](https://github.com/havv-workspaces/react-image-forge) | React UI that runs the WebAssembly core in a Web Worker pool |

The submodule pointers here are updated by hand, so they can lag behind the `dev` branch of each repository.

[Tiếng Việt](README.vi.md)

## Clone

```sh
git clone --recurse-submodules https://github.com/havv-workspaces/image-forge.git
# already cloned without submodules:
git submodule update --init
```

The UI's local mode reads the Rust build from `../../../rust/apps/image-forge`, which matches this layout. Build the Rust part first, then follow the UI README. Details, supported formats and limits: see each repository's README.

## License

MIT
