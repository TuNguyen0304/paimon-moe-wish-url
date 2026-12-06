# paimon-moe-wish-url

**English** | [Tiếng Việt](README.vi.md)

A PowerShell helper that retrieves the latest Genshin Impact wish-history URL for the Paimon Moe importer.

## Usage

1. Open Wish History in Genshin Impact on Windows and wait for it to load.
2. Open [Wish Import](https://paimon-moe.vercel.app/wish/import) and copy the displayed command.
3. Run the command in Windows PowerShell on the same PC as the game. It downloads a pinned helper script, verifies its SHA-256, runs it and removes the temporary file.
4. Paste the resulting wish URL into the importer. The URL contains a private session key; do not share it.

The helper supports Global and China on PowerShell 5.1 or later. It reads the local game cache with your normal user permissions and validates the URL with the official game service. The importer links to the exact script source so you can review it first.

## Sources and attribution

This repository is a customized distribution used by the Paimon Moe frontend; it is not the original upstream repository.

- Main script author and upstream maintainer: [jogerj](https://github.com/jogerj).
- Upstream project: [jogerj/genshin-wish-url](https://github.com/jogerj/genshin-wish-url).
- Original method and script: [MadeBaruna's Genshin wish-history URL Gist](https://gist.github.com/MadeBaruna/1d75c1d37d19eca71591ec8a31178235).
- Additional cache-path research credited in the upstream changelog: [PrimeCicada](https://github.com/PrimeCicada).
- Paimon.moe integration: [MadeBaruna/paimon-moe](https://github.com/MadeBaruna/paimon-moe).

Preserve the upstream credits and license when redistributing or changing the script.

## Related links and license

- [Paimon Moe](https://paimon-moe.vercel.app/)
- [Paimon.moe Discord](https://discord.com/channels/820601523125747712/820601523125747715/1012175730873991228)
- Licensed under the MIT License; see the [upstream repository](https://github.com/jogerj/genshin-wish-url) for its authoritative license and history.

This project is not affiliated with or endorsed by HoYoverse. Genshin Impact and its materials are trademarks and copyrights of HoYoverse.
