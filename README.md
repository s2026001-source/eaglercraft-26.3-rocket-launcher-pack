# Eaglercraft 26.3 ロケットランチャー リソースパック（3Dモデル対応）

Eaglercraft 26.3（Minecraft Java Edition 26.3 ベース / `pack_format: 97`）に対応した、軍事系ロケットランチャーの3Dリソースパックです。
Zeus Mod（Lua Mod）やコマンドと組み合わせることで、肩に担ぐスタイルの立体ロケットランチャーを表示できます。

## 特徴
* **Eaglercraft 26.3 完全対応**（`pack_format: 97` / `items/` モデル定義形式）
* **立体 3D モデル実装済み**（砲身・銃口・弾頭・照準器・グリップの立体パーツ構成）
* **肩担ぎ表示調整済み**（一人称・三人称視点でロケットランチャーらしい位置とサイズに調整）

---

## 導入方法
1. 画面右側の **[リリース (Releases)]** を開き、最新の **`RocketLauncher-26.3.zip`** をダウンロードします（※`Source code` ではなく一番上の `.zip` を選んでください）。
2. Eaglercraft 26.3 を起動し、**「設定 (Options)」→「リソースパック (Resource Packs)」** を開きます。
3. ダウンロードした `RocketLauncher-26.3.zip` を画面にドラッグ＆ドロップ（または選択）し、右側（選択中）に移動させて「完了」を押します。

---

## ゲーム内での呼び出し方（テスト用コマンド）
チャット欄で以下のコマンドを実行すると、ロケットランチャーの3Dモデルが適用されたアイテムを入手できます。

```mcfunction
/give @s minecraft:stick[minecraft:item_model="minecraft:rocket_launcher"]
```

---

## Mod制作者向けモデルID
自作の Zeus Mod（`main.lua`）などでこのリソースパックの見た目を適用する場合は、以下のモデルIDを指定してください。

* **モデルID（`item_model`）：** `minecraft:rocket_launcher`
