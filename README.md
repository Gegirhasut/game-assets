# game-assets

Downloadable game assets: a fallback download location for the games, one folder per game.

- `<game>/files/<sha256>.enc`: one asset each, named by the SHA-256 of its original content.
- `<game>/*.json.enc`: lists of assets.

The files are encrypted and only the games themselves can use them. They are not offered for reuse.
