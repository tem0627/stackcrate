# StackCrate — 導入 / Setup

[日本語](#日本語) · [English](#english) · [StackCrate](README.md)

## 日本語

サーバーにだけ導入します。プレイヤーはMODやリソースパックを入れる必要はありません。箱の操作説明や警告は日本語で、素材名はクライアントの言語で表示されます。

**新規導入専用です。** 試作版との併用や、試作版のアイテム・設定・権限の引き継ぎには対応していません。

### インストール

1. Java 25とPaper 26.2または26.3を用意します。ワールドとプレイヤーデータをバックアップし、まずはテストサーバーで試してください。Paper 26.4（ビルド65・ALPHA）でも同じJARで動作を確認しましたが、このビルドは実験版です。テストサーバーでのみお使いください。
2. [stackcrate-1.0.0-rc.5.jar をダウンロード](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.5/stackcrate-1.0.0-rc.5.jar)します。[配布ページ](https://github.com/tem0627/stackcrate/releases/tag/v1.0.0-rc.5)から入手する場合は **Assets** のJARを選んでください。**Source code** は導入に使いません。
3. サーバーが停止している状態で、JARを `plugins/` に入れて通常どおり起動します。初回起動時に `plugins/StackCrate/config.yml` が作成されます。

設定ファイルは編集しなくても使えます。起動後の配置は次のとおりです。

```text
plugins/
├── stackcrate-1.0.0-rc.5.jar
└── StackCrate/
    └── config.yml
```

### 丸石2個で動作確認

**サバイバルモード**で試してください。クリエイティブモードでは、箱のクラフトや収納などの操作が無効です。

<img src="media/rc5/recipe.png" width="480" alt="標準レシピ：作業台の中央にエンダーチェスト、その真下に空のバンドルを置くと、右に空箱が表示されます">

1. [標準レシピ](USAGE.md#日本語)で空箱を作ります。初期設定ではOP権限は不要です。管理者はゲーム内で `/stackcrate give` を使うこともできます。
2. 自分のインベントリで丸石2個をカーソルに持ち、空箱を左クリックします。箱の表示が丸石に変わり、説明欄に「収納数: 2」と表示されます。
3. 箱を主手に持って丸石を1個置き、収納数が1になったことを確認します。
4. インベントリで箱をカーソルに持ち、空き枠を右クリックします。残りの丸石が取り出され、空箱に戻れば確認完了です。

[設定を変更する](CONFIGURATION.md#日本語) · [配布条件](TERMS.md#日本語) · [不具合を報告する](https://github.com/tem0627/stackcrate/issues)

## English

Install StackCrate on the server only. Players don’t need a client mod or resource pack. Crate instructions and warnings are in Japanese. Material names follow the player’s client language.

**Use a fresh installation.** Don’t run StackCrate alongside an earlier prototype. Items, settings and permissions from prototypes are not migrated.

### Install the plugin

1. Use Paper 26.2 or 26.3 with Java 25. Back up your world and player data and try the plugin on a test server first. We also tested the same JAR on Paper 26.4 build 65 (ALPHA). That build is experimental, so use it only on a test server.
2. [Download stackcrate-1.0.0-rc.5.jar](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.5/stackcrate-1.0.0-rc.5.jar). If you’re on the [release page](https://github.com/tem0627/stackcrate/releases/tag/v1.0.0-rc.5), choose the JAR under **Assets**, not a **Source code** archive.
3. With the server stopped, put the JAR in `plugins/` and start the server normally. The first start creates `plugins/StackCrate/config.yml`.

No configuration changes are required. After startup, check for these files:

```text
plugins/
├── stackcrate-1.0.0-rc.5.jar
└── StackCrate/
    └── config.yml
```

### Test with two pieces of cobblestone

Use **Survival mode**. Creative mode disables crate crafting, deposits and other crate interactions.

<img src="media/rc5/recipe.png" width="480" alt="Default recipe: place an ender chest in the center and an empty bundle directly below it. The empty crate appears on the right.">

1. Craft an empty crate using the [default recipe](USAGE.md#english). Players don’t need operator permissions to craft one by default. Admins can also run `/stackcrate give` in game.
2. In your inventory, pick up two pieces of cobblestone with your cursor and left-click the empty crate. Its icon changes to cobblestone. The tooltip should read **収納数: 2** (two stored).
3. Hold the crate in your main hand and place one block. Check that the count drops to one.
4. In your inventory, pick up the crate with your cursor and right-click an empty slot. The last piece of cobblestone moves into that slot, leaving the crate empty.

[Configure StackCrate](CONFIGURATION.md#english) · [Distribution terms](TERMS.md#english) · [Report a bug](https://github.com/tem0627/stackcrate/issues)
