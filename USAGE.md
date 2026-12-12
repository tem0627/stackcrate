# StackCrate — 箱の使い方 / Player guide

[日本語](#日本語) · [English](#english) · [StackCrate](README.md)

## 日本語

サバイバルモードで自分のインベントリを開き、まずは丸石で試してみましょう。**空箱の見た目はチェスト、素材を入れた箱の見た目はその素材**です。箱にカーソルを合わせると「収納数」と操作方法が表示されます。

### 空箱を作る

作業台に次のように材料を並べます。カーソルに何も持っていない状態で結果欄を左または右クリックし、1個ずつ受け取ります。Shiftクリックでの一括作成はできません。

| 左 | 中央 | 右 |
| --- | --- | --- |
| ネザライトインゴット | ネザースター | ネザライトインゴット |
| シュルカーの殻 | エンダーチェスト | シュルカーの殻 |
| シュルカーの殻 | 空のバンドル | シュルカーの殻 |

これは標準レシピです。サーバーによってはレシピが異なるか、クラフトが無効になっています。

### 素材を入れる

1. 自分のインベントリで丸石をカーソルに持ち、空箱を左または右クリックします。最初に入れた素材がその箱に登録されます。
2. 箱をホットバーか通常のインベントリに入れます。自動回収が有効なら、拾った丸石が容量の範囲内で箱に入ります。空箱への自動登録はありません。オフハンドやチェスト内の箱は自動回収の対象外です。
3. ほかの素材を入れたいときは、中身をすべて取り出すか使い切ります。空になると登録が解除されます。

収納できるのは、通常2個以上スタックできる素材です。名前を付けたもの、独自データがあるもの、サーバーで除外された素材は新たに入れられません。

### 置く・取り出す

| 目的 | 操作 |
| --- | --- |
| 箱から直接置く | 箱を手に持ち、通常どおりブロックを置きます。設置できたときだけ中身が1個減ります。直接置けない素材は先に取り出してください。 |
| 最大1スタック取り出す | インベントリで箱をカーソルに持ち、空き枠を右クリックします。左クリックでは箱自体を移動します。 |
| 画面を開かずに取り出す | 箱を主手に持ち、スニークしながらブロックを左クリックします。すでに持っている同じ素材のスタックから順に補充し、合計で最大1スタック分を取り出します。 |

入りきらなかった分は箱に残り、足元には落ちません。別のプラグインのバックパックなどに箱を入れる前に、テスト用の箱で保存と取り出しを確認してください。

### ダブルクリックでまとめて出し入れする

チェストなどを閉じ、自分のインベントリで中身の入った箱をダブルクリックします。

- 同じ素材が持ち物にあり、収納対象なら、箱の上限までまとめて入ります。箱が満杯のときは何も起きません。取り出すには、箱をカーソルに持って空き枠を右クリックしてください。
- 収納できる同種の素材が持ち物になければ、空き枠に入る分だけ箱から取り出します。

### 中身を捨ててリセットする

> [!WARNING]
> **結果欄から箱を取ると、中身はすべて消え、元に戻せません。** 素材を残すには、上の取り出し操作を使ってください。

リセットが有効な場合は、中身の入った箱を1個だけ、2×2または3×3の製作枠に置きます。結果欄の「中身を破棄して空箱に戻す」で素材と数量を確認します。取り消すには入力欄から元の箱を戻すか、結果を取らずに画面を閉じてください。

[導入](SETUP.md#日本語) · [設定と権限](CONFIGURATION.md#日本語) · [不具合報告](https://github.com/tem0627/stackcrate/issues)

## English

Start in Survival mode with a few pieces of cobblestone. **An empty crate looks like a chest. A filled crate looks like the material inside.** Hover over it to see the item count (収納数) and instructions.

### Craft an empty crate

Arrange the ingredients on a crafting table as shown below. With nothing on your cursor, left- or right-click the result to take one crate at a time. Shift-clicking won’t craft a batch.

| Left | Center | Right |
| --- | --- | --- |
| Netherite ingot | Nether star | Netherite ingot |
| Shulker shell | Ender chest | Shulker shell |
| Shulker shell | Empty bundle | Shulker shell |

This is the default recipe. Your server may use a different recipe or disable crafting.

### Fill the crate

1. In your inventory, pick up cobblestone with your cursor and left- or right-click an empty crate. The first item sets the material for that crate.
2. Keep the crate in your hotbar or main inventory. With auto-pickup enabled, any cobblestone you pick up goes into the crate until it’s full. Empty crates never select a material automatically. Crates in your offhand or inside a chest don’t collect drops.
3. To switch materials, use or withdraw everything in the crate. An empty crate forgets its previous material.

Crates accept ordinary items that normally stack to at least two. You can’t deposit named items, items with custom data or materials excluded by the server.

### Build or withdraw items

| Goal | Action |
| --- | --- |
| Build directly from the crate | Hold the crate and place a block as usual. Each successful placement uses one item. Some materials must be withdrawn before placement. |
| Withdraw up to one stack | Pick up the crate with your cursor and right-click an empty inventory slot. Left-clicking moves the crate itself. |
| Withdraw without opening your inventory | Hold the crate in your main hand, sneak and left-click a block. This fills partial stacks of the same material first and withdraws up to one stack in total. |

Anything that doesn’t fit stays in the crate instead of dropping on the ground. Before storing a crate in a third-party backpack, use a test crate to check that you can save it and retrieve it with its contents intact.

### Move items in bulk

Close any chest or other container, open your own inventory and double-click a filled crate.

- If you have matching items eligible for storage, they go into the crate up to its capacity. A full crate does nothing in this case. To withdraw instead, pick up the crate and right-click an empty slot.
- If you have no matching items eligible for storage, the crate fills as many empty slots as it can.

### Discard the contents and reset the crate

> [!WARNING]
> **Taking the crafting result permanently deletes everything in the crate.** To keep the items, withdraw them instead.

If resets are enabled, place one filled crate by itself in a 2×2 or 3×3 crafting grid. Hover over the result labeled **中身を破棄して空箱に戻す** (discard contents and reset) to check the material and quantity. To cancel, take the original crate back from the input slot or close the screen without taking the result.

[Setup](SETUP.md#english) · [Configuration and permissions](CONFIGURATION.md#english) · [Report a bug](https://github.com/tem0627/stackcrate/issues)
