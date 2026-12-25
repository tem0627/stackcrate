# StackCrate | 空箱パック / Empty Crate Pack

[日本語](#日本語) · [English](#english) · [Geyser](#geyser) · [StackCrate](README.md)

[**Java Edition 26.2–26.4 · ZIP**](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.6/StackCrate-Empty-Crate-26.2-26.4-v1.zip) · [SHA-256](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.6/StackCrate-Visuals-v1.sha256)

## 日本語

**黒い枠と青緑の封印が、空箱の目印です。** 丸石を入れると丸石になり、最後の1個を取り出すと専用の見た目に戻ります。見た目だけを変える任意のパックです。箱の容量や操作は変わりません。

### Java版で使う

1. StackCrate rc.6～rc.8 が入っているサーバーで使います。上の ZIP をダウンロードし、解凍せずに保管します。
2. Minecraft の「設定」→「リソースパック」からフォルダーを開き、ZIP を入れます。
3. 一覧で **StackCrate** のパックを選んで有効にし、「完了」を押します。自分の画面だけに反映されます。
4. [空箱を作り](USAGE.md#日本語)、通常のチェストと並べてみてください。元に戻すには、このパックを無効にします。箱や中身を捨てる必要はありません。

**うまく表示されない場合：** ほかのパックもチェストのアイテム定義を変えている場合は、まずこのパックだけで確認してください。同じ定義ファイルは自動で統合されません。別のアイテムでも、チェストに同じモデル番号を使っていれば同じ見た目になります。

### 確認範囲

Java 26.2・26.3・26.4 の各公式クライアントの読み込み処理で、パック情報・立体モデル・素材の参照とチェストの判定を確認しました（各13件）。3バージョンすべてでの画面確認ではありません。Paper 26.4 ビルド65は実験版のため、テストサーバー専用です。

## English

**Look for the dark frame and turquoise seal to spot an empty crate.** Add cobblestone and the crate looks like cobblestone. Take out the last block and the seal returns. This optional pack changes appearance only. Capacity and controls stay the same.

### Java Edition setup

1. Join a server running StackCrate rc.6, rc.7 or rc.8. Download the ZIP above and keep it zipped.
2. In Minecraft, open **Options → Resource Packs → Open Pack Folder** and put the ZIP in that folder.
3. Enable the **StackCrate** pack and select **Done**. Only your client changes.
4. [Craft an empty crate](USAGE.md#english) and compare it with a regular chest. To switch back, disable the pack. Keep your crates and their contents.

**Troubleshooting:** Try this pack on its own first. Packs that replace the same chest item definition do not merge automatically. Any chest using the same model number will also display the special model.

### What we checked

We used the official Java 26.2, 26.3 and 26.4 client libraries to check pack metadata, model parsing, texture references and 13 chest selection cases per version. These checks do not establish in-game rendering on all three versions. Paper 26.4 build 65 is experimental. Use it only on a test server.

## Geyser

**管理者向け試験ファイル / Experimental files for server admins**

| ダウンロード / Download | 同じ Geyser 内の配置先 / Destination in the same Geyser instance |
| --- | --- |
| [stackcrate-bedrock.mcpack](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.6/stackcrate-bedrock.mcpack) | `packs/` |
| [stackcrate-empty-geyser.json](https://github.com/tem0627/stackcrate/releases/download/v1.0.0-rc.6/stackcrate-empty-geyser.json) | `custom_mappings/` |

統合版では Java 版の立体モデルではなく、同じ意匠のアイコンを使います。テスト環境で上の2ファイルを組み合わせてください。旧対応表との併用は避け、通常のチェストと空箱、中身を入れた箱を見比べてください。今回はコードとファイルの対応のみ確認しました。今回配布する組み合わせの実機表示、受信を辞退した場合の挙動、タッチ操作は未検証です。

Bedrock uses a matching icon, not the Java 3D model. Test both files together without an older mapping. Compare a standard chest, an empty crate and a filled crate. We checked the code and file references only. We have not tested this pair on a Bedrock device, including how it behaves if a player declines the pack or uses touch controls.

**Technical details:** `minecraft:chest` · `minecraft:custom_model_data.floats[0] = 552001` · `assets/minecraft/items/chest.json` · Geyser mapping v2 (legacy). The Java ZIP references built-in Minecraft textures and does not include copies of them.

[使い方 / Controls](USAGE.md) · [導入 / Setup](SETUP.md) · [配布条件 / Terms](TERMS.md)
