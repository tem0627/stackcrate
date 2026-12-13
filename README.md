# <img src="media/stackcrate.png" width="56" height="56" alt=""> StackCrate

**拾った丸石を、箱からそのまま設置。**

**Collect cobblestone as you mine. Build straight from the crate.**

**[JAR をダウンロード / Download 1.0.0-rc.5](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.5/stackcrate-1.0.0-rc.5.jar)** · [導入手順](SETUP.md#日本語) · [Install](SETUP.md#english) · [日本語](#日本語) · [English](#english)

Paper 26.2 / 26.3 · Java 25 · 新規導入向けベータ / Fresh installs only · Paper 26.4 ALPHA はテスト用 / Test servers only

[![丸石のStackCrate：収納数 1024 / In-game tooltip showing 1,024 cobblestone in a single crate](media/rc5/stored-1024-detail.png)](media/rc5/stored-1024.png)

丸石16スタックが、インベントリの1枠に。画像をクリックするとゲーム画面全体を確認できます。

16 stacks of cobblestone in one slot. Click the tooltip to see the full inventory.

| 丸石16スタックを1箱に / 16 stacks in one crate | 箱を手に持って建築 / Build straight from the crate |
| :---: | :---: |
| [![丸石1,024個を収納し、64個を取り出す実演 / Storing 1,024 cobblestone and taking out 64](media/rc5/stacking.gif)](media/rc5/stacking.gif) | [![丸石入りのStackCrateを手に持ったプレイヤー / A player holding a crate of cobblestone](media/rc5/held-crate.png)](media/rc5/held-crate.png) |

**字幕付き動画 / Captioned MP4s** · Java Edition 26.2 · Paper 26.2 build 135 · StackCrate 1.0.0-rc.5

| | 日本語字幕 | English captions |
| --- | --- | --- |
| 16 秒 / 16s | [丸石1,024個をまとめて運ぶ](https://github.com/tem0627/stackcrate/raw/refs/heads/main/media/rc5/1024-ja.mp4) | [Pack 16 stacks into one crate](https://github.com/tem0627/stackcrate/raw/refs/heads/main/media/rc5/1024-en.mp4) |
| 40 秒 / 40s | [クラフトから自動回収・設置まで](https://github.com/tem0627/stackcrate/raw/refs/heads/main/media/rc5/guide-ja.mp4) | [Craft, collect and build](https://github.com/tem0627/stackcrate/raw/refs/heads/main/media/rc5/guide-en.mp4) |

## 日本語

StackCrateは、大容量収納と建築補助を兼ねたストレージボックスを追加するPaperプラグインです。1箱に入る素材は1種類。たとえば、丸石を1個入れた箱を持ち歩くと、拾った丸石が自動で箱に入ります。建築するときは、箱を手に持っていつもどおりにブロックを置くだけ。1スタックごとに補充する必要はありません。

実演では[丸石16スタック](media/rc5/before-16-stacks.png)を[1箱にまとめ](media/rc5/stored-1024.png)、[64個を取り出しました](media/rc5/withdraw-960.png)。箱に残るのは960個です。1,024個は今回の例で、収納上限はサーバーの設定によって変わります。

- **プレイヤー向け：** [空箱のレシピと使い方](USAGE.md#日本語)で、素材の登録、取り出し、一括操作を確認できます。クライアント側のMODやリソースパックは不要です。
- **サーバー管理者向け：** [導入手順](SETUP.md#日本語)と[設定・権限](CONFIGURATION.md#日本語)を参照してください。レシピ、容量、収納対象から除く素材を指定できます。自動回収は初期設定で有効です。

[配布ページ](https://github.com/tem0627/stackcrate/releases/tag/v1.0.0-rc.5)の **Assets** から `stackcrate-1.0.0-rc.5.jar` を選んでください。**Source code**（zip / tar.gz）に入っているのは配布用の文書などで、JARやプラグインのソースコードではありません。

**検証環境：** Minecraft Java版、Java 25。Paper 26.2（ビルド135）、26.3（ビルド257）、26.4（ビルド65・ALPHA）で動作を確認しました。**26.4は実験版のため、テストサーバーでのみお試しください。**

新規導入向けのベータ版です。試作版のアイテム・設定・権限は引き継げません。統合版の操作、独自の外観パック、他プラグインとの組み合わせはサポート対象外です。

[配布条件](TERMS.md#日本語) · [不具合を報告する](https://github.com/tem0627/stackcrate/issues)

## English

StackCrate adds portable storage to Paper. Each storage box holds one material. Put a piece of cobblestone in a crate and keep it in your inventory. As you mine, the cobblestone you pick up goes straight into the crate. When you’re ready to build, hold the crate and place blocks as usual. You won’t need to refill your hotbar after every stack.

In the demo, [16 stacks](media/rc5/before-16-stacks.png) fit into [one crate](media/rc5/stored-1024.png). [Taking out 64 blocks](media/rc5/withdraw-960.png) leaves 960 inside. The 1,024 blocks are an example, not a fixed limit. Server admins set the capacity. In-game instructions are in Japanese.

- **Players:** See the [recipe and controls](USAGE.md#english) to get started, withdraw up to one stack or move items in bulk. No client mod or resource pack is required.
- **Server admins:** Follow the [setup guide](SETUP.md#english), then [configure the recipe, capacity and excluded materials](CONFIGURATION.md#english). Automatic pickup is on by default.

Download `stackcrate-1.0.0-rc.5.jar` from **Assets** on the [release page](https://github.com/tem0627/stackcrate/releases/tag/v1.0.0-rc.5). The **Source code** archives contain the distribution repository’s files, not the plugin source or the JAR.

**Tested on:** Minecraft Java Edition with Java 25 and Paper 26.2 build 135, 26.3 build 257 and 26.4 build 65 (ALPHA). **Paper 26.4 build 65 is experimental. Use it only on a test server.**

This beta is for fresh installations only. It does not migrate items, settings or permissions from earlier prototypes. Bedrock controls, custom visual packs and compatibility with other plugins are outside the scope of this beta.

[Distribution terms](TERMS.md#english) · [Report a bug](https://github.com/tem0627/stackcrate/issues)

## クレジット / Credits

[scalar001さんのStorageBox MOD](https://www.curseforge.com/minecraft/mc-mods/storagebox-mod)に着想を得た、非公式の独立実装です。元のMODの移植ではなく、保存データに互換性はありません。開発には生成AIを活用しています。

StackCrate is an independent, unofficial plugin inspired by [StorageBox MOD by scalar001](https://www.curseforge.com/minecraft/mc-mods/storagebox-mod). It is not a port and cannot import the original mod’s saved data. StackCrate was developed with the help of generative AI.

ロゴは生成AIで作成しました。スクリーンショットと動画は実際のゲーム画面を撮影したものです。

The project icon is AI-generated. The screenshots and videos show actual gameplay.

StackCrateはMinecraftの公式製品ではなく、MojangおよびMicrosoftの承認を受けたものでも、両社と提携したものでもありません。

StackCrate is not an official Minecraft product and is not approved by or affiliated with Mojang or Microsoft.

## 運営を応援する / Support

[Ko-fi](https://ko-fi.com/sikugoma)から作者のコミュニティ運営を任意で支援できます。支援の有無で、ダウンロードできるファイルや機能、更新内容は変わりません。

You can support the maintainer’s community on [Ko-fi](https://ko-fi.com/sikugoma). Donations are optional. Everyone gets the same downloads, features and updates.
