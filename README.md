# Zerolang Demos

English · [中文](README.zh-CN.md)

## Tide

Type a word and let it dissolve. Hit **Reverse** halfway through. The waves recover every letter from just their last two states, without recording a single frame.

[Play Tide](https://narmi924.github.io/zerolang-demos/#en) · [168-byte Wasm core](tide.hex)

## Duet

From the front you see 你 (you). Turn 90° and you see 我 (me). Every bead stays in place. Drag the sculpture or try your own pair of letters.

[Play Duet](https://narmi924.github.io/zerolang-demos/faces.html#en) · [195-byte Wasm core](faces.hex)

---

Both cores were written directly in hex and verified with [Zerolang](https://github.com/vercel-labs/zerolang). The browser handles the controls and rendering.

Have another experiment? We'd love to try it. Send a pull request to [this fork's `demos` branch](https://github.com/narmi924/zerolang-demos/tree/demos) with a playable example and its hand-written `.hex` source.
