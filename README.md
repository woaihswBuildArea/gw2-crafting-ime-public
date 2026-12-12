# Crafting IME

Crafting IME is a [Nexus](https://github.com/RaidcoreGG/Nexus#installation) addon for Guild Wars 2 on Windows. It lets you type Chinese directly into the game's search fields with your usual input method (IME). There are no settings or extra windows.

[Download crafting_ime.dll](https://github.com/woaihswBuildArea/gw2-crafting-ime-public/releases/latest/download/crafting_ime.dll) · [Release notes](https://github.com/woaihswBuildArea/gw2-crafting-ime-public/releases)

## What it fixes

| Search field | Where it works | What changes |
| --- | --- | --- |
| Crafting recipe search | International and Chinese clients | You can finish typing Pinyin and select a candidate while the recipe list updates. |
| Trading Post search | Chinese client with the interface set to Chinese, on Home, Buy, Sell, and My Transactions | The search field keeps your selected Chinese characters when the page refreshes. For example, typing `pingzhuang` and selecting 瓶装 keeps 瓶装 in the field while inventory or orders finish loading. |

You can search your inventory, current orders, and past transactions. The addon leaves the Gem Store and order actions unchanged.

## Install

1. Install Nexus and exit Guild Wars 2 completely.
2. Open [Releases](https://github.com/woaihswBuildArea/gw2-crafting-ime-public/releases) and download `crafting_ime.dll` from the latest release's **Assets**.
3. Place the DLL in the `addons` folder next to `Gw2-64.exe`. Keep only one copy of the addon.

   ```text
   Guild Wars 2/
   ├── Gw2-64.exe
   └── addons/
       └── crafting_ime.dll
   ```

4. Start the game and check that Nexus lists **Crafting IME** as loaded. Open recipe search and type with your usual IME.

## Updates and removal

Nexus checks for new releases when you start the game. Make sure updates for **Crafting IME** are enabled. If your version of Nexus offers an update mode, choose **Automatic**. Nexus can download and load the new version during startup. If it asks you to restart, exit the game completely and start it again.

To update manually, exit the game and replace the DLL with the latest release.

To uninstall, exit the game and remove `addons/crafting_ime.dll`.

## Compatibility

The two fixes run independently. A game update may cause one fix to turn off while the other continues working. If a search stops working, check the Nexus log for **Crafting IME** and look for a newer release.

<details>
<summary>Third-party notice for the Nexus API header</summary>

```text
MIT License

Copyright (c) 2023-2025 Raidcore.GG

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

</details>
