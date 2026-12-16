# FreeForPeople AI — project identity

- Product display name: FreeForPeople AI
- macOS bundle identifier: `com.freeforpeople.ai`
- Python package and command: `freeforpeople`
- Swift targets: `FreeForPeopleApp`, `FreeForPeopleClient`, `FreeForPeopleCore`
- Intended GitHub repository: `jeevankag2006-tech/freeforpeople-ai`
- New visual identity: navy, teal and a four-point spark; replaced app icon, SVG icons, brand logos, documentation illustrations and animated demo.
- The demo and visual assets are concept illustrations, not recordings of the application. Existing test fixtures are retained for test compatibility.
- Original MIT copyright and permission notice are preserved in LICENSE. This is an independently branded derivative, not a from-scratch implementation.
- Update feeds, installer links and GitHub Pages links point to the intended repository and require publication. No release assets or signing keys have been configured.

## Build on Apple silicon macOS 14+

```sh
xcode-select --install # only if Command Line Tools are missing
make app
open app/build/FreeForPeople.app
```

Static validation: Python, JSON, TOML, plist, XML and shell syntax checked; Swift package manifest resolved. Full macOS compilation, end-to-end execution, Windows MSI and Linux AppImage builds were not run in the Linux preparation environment.
