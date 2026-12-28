# StackCrate — 箱の使い方 / Player guide

[日本語](#日本語) · [English](#english) · [StackCrate](README.md)

## 日本語

この日本語ガイドの画像と動画は、rc.5の日本語表示で撮影したものです。rc.6では一部の説明や警告の文言が変わりました。

[操作ガイド（40秒・日本語字幕付きMP4）](https://github.com/tem0627/stackcrate/raw/refs/heads/main/media/rc5/guide-ja.mp4) · [一括収納の実演（16秒・日本語字幕付きMP4）](https://github.com/tem0627/stackcrate/raw/refs/heads/main/media/rc5/1024-ja.mp4)

サバイバルモードで自分のインベントリを開き、まずは丸石で試してみましょう。空箱は通常のチェストと同じ見た目です。[任意のパック](PACKS.md#日本語)を使うと、空箱に青緑の封印が付きます。**素材を入れると、どちらも中身の見た目に変わります。**箱にカーソルを合わせると「収納数」（英語では「Stored」）と操作方法が表示されます。

箱の説明や警告は[サーバーの表示言語](CONFIGURATION.md#表示言語)に従い、素材名は自分のゲームの言語で表示されます。言語の切替後も、以前の箱はそのまま使えます。古い表示が残っていたら、素材を出し入れしてみてください。**表示を変えるためにリセットする必要はありません。**

### 空箱を作る

作業台に次のように材料を並べます。カーソルに何も持っていない状態で結果欄を左または右クリックし、1個ずつ受け取ります。Shiftクリックでの一括作成はできません。

| 左 | 中央 | 右 |
| --- | --- | --- |
| ネザライトインゴット | ネザースター | ネザライトインゴット |
| シュルカーの殻 | エンダーチェスト | シュルカーの殻 |
| シュルカーの殻 | 空のバンドル | シュルカーの殻 |

これは標準レシピです。サーバーによってはレシピが異なるか、クラフトが無効になっています。

<img src="media/rc5/recipe.png" width="560" alt="作業台の中央にエンダーチェスト、下段中央に空のバンドルを置いた標準レシピと結果欄の空箱">

### 素材を入れる

1. 自分のインベントリで丸石をカーソルに持ち、空箱を左または右クリックします。最初に入れた素材がその箱に登録されます。
2. 箱をホットバーか通常のインベントリに入れます。自動回収が有効なら、拾った丸石が容量の範囲内で箱に入ります。空箱への自動登録はありません。オフハンドやチェスト内の箱は自動回収の対象外です。
3. ほかの素材を入れたいときは、中身をすべて取り出すか使い切ります。空になると登録が解除されます。

収納できるのは、通常2個以上スタックできる素材です。名前を付けたもの、独自データがあるもの、サーバーで除外された素材は新たに入れられません。

| 丸石を手動で登録 | 同じ素材を自動回収 |
| --- | --- |
| ![空箱に丸石64個を入れた状態](media/rc5/stored-64.png) | ![丸石をさらに64個拾い、収納数が128個に増えた状態](media/rc5/pickup-128.png) |

### 置く・取り出す

| 目的 | 操作 |
| --- | --- |
| 箱から直接置く | 箱を手に持ち、通常どおりブロックを置きます。設置できたときだけ中身が1個減ります。直接置けない素材は先に取り出してください。 |
| 最大1スタック取り出す | インベントリで箱をカーソルに持ち、空き枠を右クリックします。左クリックでは箱自体を移動します。 |
| 画面を開かずに取り出す | 箱を主手に持ち、スニークしながらブロックを左クリックします。すでに持っている同じ素材のスタックから順に補充し、合計で最大1スタック分を取り出します。 |

入りきらなかった分は箱に残り、足元には落ちません。別のプラグインのバックパックなどに箱を入れる前に、テスト用の箱で保存と取り出しを確認してください。

| 直接設置の例 | 空き枠に取り出す例 |
| --- | --- |
| ![64個入りの箱から丸石を1個置き、残りは63個](media/rc5/placed-63.png) | ![1,024個から64個を取り出し、箱に残った丸石は960個](media/rc5/withdraw-960.png) |

### ダブルクリックでまとめて出し入れする

チェストなどを閉じ、自分のインベントリで中身の入った箱をダブルクリックします。

- 同じ素材が持ち物にあり、収納対象なら、箱の上限までまとめて入ります。箱が満杯のときは何も起きません。取り出すには、箱をカーソルに持って空き枠を右クリックしてください。
- 収納できる同種の素材が持ち物になければ、空き枠に入る分だけ箱から取り出します。

| 収納前：丸石16スタック | 収納後：1箱に1,024個 |
| --- | --- |
| ![丸石64個のスタックが16枠を使っている](media/rc5/before-16-stacks.png) | ![最初のスタックを登録し、ダブルクリックで残りの丸石も収納した状態](media/rc5/stored-1024.png) |

[一括で取り出した例](media/rc5/bulk-withdraw.png)では、丸石127個が64個と63個に分かれて手元に戻り、箱が空になりました。

### 村人・行商人と取引する

取引一覧で商品を選ぶと、村人や行商人の取引画面に支払い用のアイテムが自動で入ります。エメラルドや本の代わりに箱が選ばれそうなときは、StackCrate が自動入力を止めます。箱の中身を直接支払いに使うことはできません。

**警告が出たら、その画面では購入できません。** 前の商品が表示されたままでも、手動で支払わないでください。

1. 支払い欄に箱があれば、カーソルに何も持たずに左クリックで回収し、取引画面を閉じます。
2. 支払いに必要な分を取り出し、該当する素材の箱をチェストに預けます。
3. 取引画面を開き直し、商品を選び直します。結果欄に欲しい品があることを確認してから受け取ってください。

**かまど：** 通常、箱は燃料欄に入れられません。すでに入っている場合は、**カーソルに何も持たずに燃料欄の箱を左クリック**して、インベントリに戻してください。空バケツを収納した箱が入っている間は、濡れたスポンジの精錬が止まります。水をくむには普通の空バケツを使います。

### 中身を捨ててリセットする

> [!WARNING]
> **結果欄から箱を取ると、中身はすべて消え、元に戻せません。** 素材を残すには、上の取り出し操作を使ってください。

リセットが有効な場合は、中身の入った箱を1個だけ、2×2または3×3の製作枠に置きます。結果欄にカーソルを合わせ、素材と個数を確認します。rc.6の日本語表示では「中身をすべて破棄して空箱に戻す」と表示されます。中身を残すには、結果を取らずに製作枠から元の箱を取り出すか、画面を閉じてください。

<img src="media/rc5/reset-warning.png" width="560" alt="リセット確定前の警告。この例では結果を取ると丸石960個が消えます">

[導入](SETUP.md#日本語) · [設定と権限](CONFIGURATION.md#日本語) · [不具合報告](https://github.com/tem0627/stackcrate/issues)

## English

[Store and withdraw (18s MP4)](https://github.com/tem0627/stackcrate/raw/refs/heads/main/media/rc6/1024-en.mp4) · [Full guide: cancel a reset, collect drops and build (40s MP4)](https://github.com/tem0627/stackcrate/raw/refs/heads/main/media/rc6/guide-en.mp4)

Both videos show rc.6 with English tooltips and captions. Some screenshots below show the same controls in Japanese on rc.5.

Start in Survival mode with a few pieces of cobblestone. An empty crate looks like a chest by default. With the [optional resource pack](PACKS.md#english), it has a turquoise seal. **Either way, a filled crate looks like the material inside.** Hover over a crate to see the item count (**Stored** or **収納数**) and instructions.

Your admin sets the [server language](CONFIGURATION.md#server-language) for crate instructions and warnings. Material names follow your game language. If a crate still shows the old text after a language change, deposit or withdraw items to refresh it. **You don’t need to reset the crate.**

<img src="media/rc6/empty-en.png" width="560" alt="Empty StackCrate with its English tooltip in rc.6">

### Craft an empty crate

Arrange the ingredients on a crafting table as shown below. With nothing on your cursor, left- or right-click the result to take one crate at a time. Shift-clicking won’t craft a batch.

| Left | Center | Right |
| --- | --- | --- |
| Netherite ingot | Nether star | Netherite ingot |
| Shulker shell | Ender chest | Shulker shell |
| Shulker shell | Empty bundle | Shulker shell |

This is the default recipe. Your server may use a different recipe or disable crafting. The screenshot below shows rc.5 with the Japanese UI.

<img src="media/rc5/recipe.png" width="560" alt="The default recipe with an ender chest in the center, an empty bundle below it and an empty crate in the result slot">

### Fill the crate

1. In your inventory, pick up cobblestone with your cursor and left- or right-click an empty crate. The first item sets the material for that crate.
2. Keep the crate in your hotbar or main inventory. With auto-pickup enabled, any cobblestone you pick up goes into the crate until it’s full. Empty crates never select a material automatically. Crates in your offhand or inside a chest don’t collect drops.
3. To switch materials, use or withdraw everything in the crate. An empty crate forgets its previous material.

Crates accept ordinary items that normally stack to at least two. You can’t deposit named items, items with custom data or materials excluded by the server.

| First stack, added by hand (rc.5, Japanese) | Next stack, collected automatically (rc.5, Japanese) |
| --- | --- |
| ![The crate holds 64 cobblestone blocks](media/rc5/stored-64.png) | ![Picking up 64 more brings the count to 128](media/rc5/pickup-128.png) |

### Build or withdraw items

| Goal | Action |
| --- | --- |
| Build directly from the crate | Hold the crate and place a block as usual. Each successful placement uses one item. Some materials must be withdrawn before placement. |
| Withdraw up to one stack | Pick up the crate with your cursor and right-click an empty inventory slot. Left-clicking moves the crate itself. |
| Withdraw without opening your inventory | Hold the crate in your main hand, sneak and left-click a block. This fills partial stacks of the same material first and withdraws up to one stack in total. |

Anything that doesn’t fit stays in the crate instead of dropping on the ground. Before storing a crate in a third-party backpack, use a test crate to check that you can save it and retrieve it with its contents intact.

| Placing a block (rc.5, Japanese) | Withdrawing a stack (rc.6, English) |
| --- | --- |
| ![Placing one of 64 blocks leaves 63 in the crate](media/rc5/placed-63.png) | ![Taking 64 blocks out of 1,024 leaves 960 in the crate](media/rc6/withdraw-960-en.png) |

### Move items in bulk

Close any chest or other container, open your own inventory and double-click a filled crate.

- If you have matching items eligible for storage, they go into the crate up to its capacity. A full crate does nothing in this case. To withdraw instead, pick up the crate and right-click an empty slot.
- If you have no matching items eligible for storage, the crate fills as many empty slots as it can.

| Before: 16 stacks (rc.5, Japanese) | After: 1,024 blocks in one crate (rc.6, English) |
| --- | --- |
| ![Sixteen slots each hold 64 blocks of cobblestone](media/rc5/before-16-stacks.png) | ![A filled StackCrate with a stored count of 1,024](media/rc6/stored-1024-en.png) |

In this [bulk withdrawal example (rc.5, Japanese)](media/rc5/bulk-withdraw.png), 127 blocks return to the hotbar in stacks of 64 and 63, leaving the crate empty.

### Trade with villagers and wandering traders

Selecting an offer normally fills the payment slots for you. If Minecraft would pick a crate instead of a loose emerald, book or other item, StackCrate stops autofill. Trades never draw from a crate’s contents.

**A warning blocks purchases in that window.** The previous offer may still be visible. Don’t try to pay for it manually.

1. If a crate is in a payment slot, left-click it with an empty cursor to pick it up. Close the trade window.
2. Withdraw the items you need and put any crates of those items in a chest.
3. Open the trade window again, select the offer and check the result before taking it.

**Furnaces:** StackCrate blocks normal attempts to put a crate in the fuel slot. If one is already there, **left-click the crate with an empty cursor** and put it back in your inventory. A crate of empty buckets in that slot stops a wet sponge from drying. Use a regular empty bucket to collect the water.

### Discard the contents and reset the crate

> [!WARNING]
> **Taking the crafting result permanently deletes everything in the crate.** To keep the items, withdraw them instead.

If resets are enabled, place one filled crate by itself in a 2×2 or 3×3 crafting grid. Hover over the result to check the material and quantity. In rc.6 with English enabled, the result reads **Discard all contents and keep the box**. To cancel, take the original crate back from the input slot or close the screen without taking the result.

<img src="media/rc6/reset-warning-en.png" width="560" alt="English reset warning in rc.6: taking the result permanently deletes everything in the crate">

[Setup](SETUP.md#english) · [Configuration and permissions](CONFIGURATION.md#english) · [Report a bug](https://github.com/tem0627/stackcrate/issues)
