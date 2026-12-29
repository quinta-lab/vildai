# Vildai 0.17.0-preview.1

This is the first public beta of Vildai, a Mac app for making physical things with the coding agent that you already use. It is free.

## Before you download

- You need a Mac with Apple silicon (M1 or later).
- You need a coding agent that is installed and signed in, such as Claude Code or Codex. The README has [the full list](https://github.com/quinta-lab/vildai#what-you-need).
- **macOS blocks the first start.** Apple has not checked this app, because we don't have an Apple developer account yet. Go on only if you downloaded the file from this page. The README has [the steps](https://github.com/quinta-lab/vildai#open-it-for-the-first-time).

## What is in it

- Ask an agent for a table, a lamp or a case. It writes a Design, a text file with sizes, parts, joins and checks. Vildai builds the Design and gives you a 3D model, pictures, drawings, a cut list and a materials list.
- Follow the build steps on the model.
- Open STEP, STL, 3MF, OBJ, GLB, glTF and Blender files in the chat.
- Click a part of a model, or point at an area of a picture, and ask about it.
- Keep a list of your own tools, so an agent can plan around them.
- Run agents side by side, in tabs and split windows.

## What to know

- A check tests only what the Design asks for. Measure before you cut or buy.
- We have tested OpenCode, Antigravity and Hermes Agent less than the other agents.
- Vildai finds new versions by itself and shows an **Update to** button. Your chats, settings and projects stay.
- There is no Vildai app for phones yet, and Vildai can't use a second computer yet.

Please [tell us about problems](https://github.com/quinta-lab/vildai/issues/new/choose). Issues are public, so leave out private data.

## Check the file

| File | SHA-256 |
|---|---|
| `Vildai_0.17.0-preview.1_aarch64.dmg` | `5db6dbd40b87e923a843ec81d261cfd106a44512ad45ecf89c7616e6b339180a` |

To compare, open Terminal and run:

```sh
shasum -a 256 ~/Downloads/Vildai_0.17.0-preview.1_aarch64.dmg
```

If the result differs, delete the file and download it again from this page.

Vildai is a fork of [MonoCode](https://github.com/hardbeat920/monocode) by Nick (hardbeat920), under the MIT licence.
