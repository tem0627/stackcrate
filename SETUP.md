# StackCrate — 導入 / Setup

[日本語](#日本語) · [English](#english) · [StackCrate](README.md)

## 日本語

StackCrateはサーバーにだけ導入します。プレイヤーにMODやリソースパックは不要です。箱の説明や警告は初期設定では日本語です。管理者は[サーバー全体の表示言語](CONFIGURATION.md#表示言語)を英語に切り替えられます。素材名はプレイヤーごとのゲームの言語で表示されます。

普通のチェストと空箱を見分けたい場合は、[空箱用のリソースパック](PACKS.md#日本語)をお試しください。Java版では自分の画面だけに適用でき、サーバーの再起動は不要です。

### 新規導入・rc.5～rc.8からの更新

Java 25とPaper 26.2（ビルド135）または26.3（ビルド257）を用意します。**Paper 26.4（ビルド65・ALPHA）は実験版です。テストサーバーでのみお使いください。**

1. [stackcrate-1.0.0-rc.9.jar をダウンロード](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.9/stackcrate-1.0.0-rc.9.jar)します。[配布ページ](https://github.com/tem0627/stackcrate/releases/tag/v1.0.0-rc.9)では **Assets** のJARを選んでください。**Source code** は導入に使いません。
2. まずテストサーバーで試してください。サーバーを停止し、ワールド、プレイヤーデータ、既存の設定をバックアップします。
3. 新規導入ならJARを `plugins/` に入れます。**rc.5～rc.8からの更新なら、古いJARを新しいJARに差し替え、`plugins/StackCrate/config.yml` は残します。** 2つのJARを同時に入れないでください。
4. 通常どおり起動します。初回起動時は設定ファイルが自動で作成されます。日本語で使う場合は、rc.5の設定ファイルに `display.language` を追加する必要はありません。

起動時にセーフモードの警告が出たら、[設定項目](CONFIGURATION.md#日本語)の綴り・重複・空欄を確認してください。

rc.5～rc.8の箱はそのまま使えます。箱の表示は素材を出し入れしたときに更新されます。**表示を変えるために箱をリセットしないでください。製作枠に箱を置いて結果を取ると、中身が永久に消えます。** 旧StorageBox試作版との併用や、試作版のアイテム・設定・権限の引き継ぎには対応していません。

```text
plugins/
├── stackcrate-1.0.0-rc.9.jar
└── StackCrate/
    └── config.yml
```

### 丸石2個で動作確認

**サバイバルモード**で試してください。クリエイティブモードでは、箱のクラフトや収納などの操作が無効です。

標準レシピの例（rc.5・日本語表示）

<img src="media/rc5/recipe.png" width="480" alt="標準レシピ：作業台の中央にエンダーチェスト、その真下に空のバンドルを置くと、右に空箱が表示されます">

1. [標準レシピ](USAGE.md#日本語)で空箱を作ります。初期設定ではOP権限は不要です。管理者はゲーム内で `/stackcrate give` を使うこともできます。
2. 自分のインベントリで丸石2個をカーソルに持ち、空箱を左クリックします。箱の見た目が丸石に変わり、説明欄に「収納数: 2」（英語では「Stored: 2」）と表示されます。
3. 箱を主手に持って丸石を1個置き、収納数が1になったことを確認します。
4. インベントリで箱をカーソルに持ち、空き枠を右クリックします。残りの丸石が取り出され、空箱に戻れば確認完了です。

[設定を変更する](CONFIGURATION.md#日本語) · [配布条件](TERMS.md#日本語) · [不具合を報告する](https://github.com/tem0627/stackcrate/issues)

## English

Install StackCrate on the server only. Players don’t need a client mod or resource pack. Instructions and warnings are in Japanese by default. Admins can [switch the server to English](CONFIGURATION.md#server-language). Minecraft displays material names in each player’s game language.

Want to tell empty crates apart from regular chests? Java players can [enable the optional pack](PACKS.md#english) on their own client. No server restart is needed.

### Install or update from rc.5 through rc.8

Use Java 25 with Paper 26.2 build 135 or 26.3 build 257. **Paper 26.4 build 65 (ALPHA) is experimental. Use it only on a test server.**

1. [Download stackcrate-1.0.0-rc.9.jar](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.9/stackcrate-1.0.0-rc.9.jar). On the [release page](https://github.com/tem0627/stackcrate/releases/tag/v1.0.0-rc.9), choose the JAR under **Assets**, not a **Source code** archive.
2. Try the plugin on a test server first. Stop the server and back up the world, player data and any existing configuration.
3. For a new installation, put the JAR in `plugins/`. **Updating from rc.5 through rc.8? Replace the old JAR and keep `plugins/StackCrate/config.yml`.** Don’t leave both JARs in the folder.
4. Start the server normally. StackCrate creates the configuration file on first use. For English, set `display.language` to `en` and restart. An rc.5 configuration without that setting continues to use Japanese.

If the server logs a safe mode warning, [check your settings](CONFIGURATION.md#english) for typos, duplicates or blank values.

You can keep using your crates from rc.5 through rc.8. Their text updates when you deposit or withdraw items. **Don’t reset a crate to change its language. Taking the crafting result permanently deletes its contents.** Running StackCrate alongside earlier StorageBox prototypes is unsupported. StackCrate doesn’t import their items, settings or permissions.

```text
plugins/
├── stackcrate-1.0.0-rc.9.jar
└── StackCrate/
    └── config.yml
```

### Test with two pieces of cobblestone

Use **Survival mode**. Creative mode disables crate crafting, deposits and other crate interactions.

Default recipe (rc.5, Japanese UI)

<img src="media/rc5/recipe.png" width="480" alt="Default recipe: place an ender chest in the center and an empty bundle directly below it. The empty crate appears on the right.">

1. Craft an empty crate using the [default recipe](USAGE.md#english). Players don’t need operator permissions to craft one by default. Admins can also run `/stackcrate give` in game.
2. In your inventory, pick up two pieces of cobblestone with your cursor and left-click the empty crate. Its icon changes to cobblestone. The tooltip should read **Stored: 2** (or **収納数: 2** in Japanese).
3. Hold the crate in your main hand and place one block. Check that the count drops to one.
4. In your inventory, pick up the crate with your cursor and right-click an empty slot. The last piece of cobblestone moves into that slot, leaving the crate empty.

[Configure StackCrate](CONFIGURATION.md#english) · [Distribution terms](TERMS.md#english) · [Report a bug](https://github.com/tem0627/stackcrate/issues)
