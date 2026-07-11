# DivineCrates

Animated reward crates for Paper 1.21.x / 1.26.x, with real per-player language
detection — every player reads messages in their own client's language,
automatically, out of the box in 16 languages.

This repository distributes the **Free edition** as a ready-to-use, prebuilt
plugin jar. It is not an open-source code repository — see [License](#license)
below.

## Features (Free edition)

- 2 animations built on Paper's native Display entities (Spin, Particle Burst) —
  no PacketEvents/ProtocolLib required.
- Up to 3 simultaneous crate openings on the server at once (configurable).
- Item, Command, or both reward types, with full binary preservation of lore,
  enchantments, and other plugins' item data.
- Physical and virtual keys (physical checked first, virtual as a fallback).
- Physical crate chests: `/divinecrates give` hands out a placeable block item
  that registers itself when placed — no raycast/setblock dance required.
- Read-only content preview (left-click a chest, or `/crate preview <name>`).
- Basic in-game reward editor — add/remove/rename straight from your inventory.
- Real multi-language support: 16 languages included, detected per player.
- Folia-ready.

Need more animations, unlimited simultaneous crates, the no-gambling Selective
reward mode, or reward limits? Those are in **DivineCrates Premium**, available
on SpigotMC.

## Installation

1. Download the latest `DivineCrates-Free-*.jar` from the
   [Releases](../../releases) page of this repository.
2. Drop it into your server's `plugins/` folder.
3. Restart the server.

Requires Paper (or a Paper fork) **1.21.x** or **1.26.x**, Java 21+.

## Links

- SpigotMC resource page: _add once published_
- Support: _add your Discord/support link once you have one_

## License

This repository distributes a **compiled, obfuscated build only** — no source
code is published here. You may download and use this jar on your own
server(s) free of charge. You may **not** decompile, reverse-engineer, modify,
rehost, resell, or redistribute this jar (or a derivative of it) without
permission from the author.

© Matías Genovese. All rights reserved.
