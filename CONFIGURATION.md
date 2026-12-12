# StackCrate — 設定と権限 / Admin guide

[日本語](#日本語) · [English](#english) · [StackCrate](README.md)

## 日本語

初回起動時に `plugins/StackCrate/config.yml` が作成されます。設定を編集したら、サーバーを通常どおり再起動してください。

### 設定項目と初期値

| 設定 | 初期値 | 変更するとどうなるか |
| --- | --- | --- |
| `crafting.enabled` | `true` | `false` にすると新しい箱のクラフトを停止します。既存の箱の利用と管理コマンドによる配布は可能です。 |
| `crafting.shape` / `crafting.ingredients` | [標準の3×3レシピ](USAGE.md#日本語) | 配置と材料を指定します。変更するときは両方を設定してください。 |
| `storage.max-items-per-box` | `9223372036854775807` | 箱1個の収納上限です。引用符を付けずに正の整数を指定します。 |
| `storage.excluded-materials` | `[]` | 新たに収納・自動回収できない素材を、スタック可能なアイテムのIDで指定します。 |
| `auto-pickup.enabled` | `true` | 登録済みの素材を拾うと、ホットバーや通常のインベントリにある対応する箱に入ります。 |
| `reset.enabled` | `true` | 製作枠で箱をリセットできます。**結果を取ると中身が消えます。** 破棄を防ぐには `false` にします。 |
| `display.glint` | `true` | 中身のある箱に光沢を付けます。エンチャントの効果は付かず、外観パックの設定も変わりません。 |

容量を下げたり、素材を除外したりしても、すでに入っているアイテムは消えません。上限を超えた分も取り出せます。

### 設定例

次の例では、銅インゴット・エンダーパール・樽で箱を作れるようにし、容量を4,096個に制限します。ダイヤモンドとネザライトブロックは新たに収納できません。製作枠でのリセットも無効にします。

既存の項目を**編集**してください。同じファイルに `crafting:` などの見出しを重複して追加しないでください。

```yaml
crafting:
  enabled: true
  shape: ["CRC", "CBC", "CCC"]
  ingredients:
    C: minecraft:copper_ingot
    R: minecraft:ender_pearl
    B: minecraft:barrel
storage:
  max-items-per-box: 4096
  excluded-materials: [minecraft:diamond, minecraft:netherite_block]
reset:
  enabled: false
```

レシピは縦横それぞれ1～3マスで、各行の長さをそろえます。材料には英大文字を1文字ずつ割り当て、空きマスは半角スペースで表します。各行は引用符で囲みます。

**設定エラーでセーフモードになったら：** 新しい箱の作成、収納、自動回収、リセットは停止します。既存の箱からは取り出せます。サーバーログを確認し、設定を修正してから再起動してください。

### 管理コマンド

必要な権限は `stackcrate.admin` です。初期設定ではOPが持ちます。権限管理プラグインを使えば、特定の役割にこの権限を付与できます。通常のクラフト・収納・取り出し・自動回収・設置にこの権限は不要です。このベータ版には操作ごとの個別権限はありません。

| コマンド | 動作 |
| --- | --- |
| `/stackcrate give` | 自分に空箱を1個渡します。ゲーム内専用です。 |
| `/stackcrate give <プレイヤー名>` | オンラインのプレイヤーに空箱を1個渡します。コンソールではプレイヤー名が必須です。 |
| `/stackcrate inspect` | 主手に持った箱の素材と収納数を表示します。ゲーム内専用です。 |

空箱を受け取るプレイヤーには、インベントリに空き枠が必要です。

[導入](SETUP.md#日本語) · [箱の使い方](USAGE.md#日本語)

## English

StackCrate creates `plugins/StackCrate/config.yml` on first startup. After editing it, restart the server normally to apply your changes.

### Settings and defaults

| Setting | Default | What it controls |
| --- | --- | --- |
| `crafting.enabled` | `true` | Set to `false` to disable crafting new crates. Players can still use existing crates, and admins can still give them out. |
| `crafting.shape` / `crafting.ingredients` | [Default 3×3 recipe](USAGE.md#english) | Define the layout and ingredients together when changing the recipe. |
| `storage.max-items-per-box` | `9223372036854775807` | Maximum number of items per crate. Use a positive integer without quotes. |
| `storage.excluded-materials` | `[]` | List the IDs of stackable items to block new deposits and automatic pickup of those materials. |
| `auto-pickup.enabled` | `true` | Matching drops go into crates in the player’s hotbar or main inventory. |
| `reset.enabled` | `true` | Allows players to reset a crate in a crafting grid. **Taking the result destroys the contents.** Set to `false` to disable this action. |
| `display.glint` | `true` | Adds a glint to filled crates. It doesn’t add an enchantment or change resource pack settings. |

Lowering the capacity or excluding a material doesn’t remove existing contents. Players can still withdraw every item, even if the crate now exceeds the limit.

### Example configuration

This recipe uses copper ingots, an ender pearl and a barrel. Each crate holds up to 4,096 items. The example also blocks new deposits of diamonds and netherite blocks and disables crafting resets.

**Edit the existing sections.** Don’t add a second `crafting:` or duplicate any other top-level key.

```yaml
crafting:
  enabled: true
  shape: ["CRC", "CBC", "CCC"]
  ingredients:
    C: minecraft:copper_ingot
    R: minecraft:ender_pearl
    B: minecraft:barrel
storage:
  max-items-per-box: 4096
  excluded-materials: [minecraft:diamond, minecraft:netherite_block]
reset:
  enabled: false
```

Use one to three rows of equal width, with one to three slots per row. Assign a single uppercase letter to each ingredient, use spaces for empty slots and put quotes around each row.

**If a configuration error triggers safe mode:** Crafting, deposits, automatic pickup and resets stop. Players can still withdraw items. Check the server log, fix the configuration and restart the server.

### Admin commands

All admin commands require `stackcrate.admin`. Server operators have this permission by default. You can also assign it to a role using a permissions plugin. Players don’t need this permission to craft crates, store or withdraw items, collect drops or place blocks. This beta doesn’t have separate permissions for each action.

| Command | Effect |
| --- | --- |
| `/stackcrate give` | Gives you one empty crate. In game only. |
| `/stackcrate give <player>` | Gives one empty crate to an online player. The player name is required when running the command from the console. |
| `/stackcrate inspect` | Shows the material and item count in the crate in your main hand. In game only. |

The recipient needs an empty inventory slot to receive a crate.

[Setup](SETUP.md#english) · [Player guide](USAGE.md#english)
