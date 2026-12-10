# Defaulter

[English](README.md)

複数のAnimator Controllerに含まれるWrite Defaultsの設定を一括で切り替えるためのUnity Editor用ツールです。

## 概要

- **Unityバージョン：** 6000.0.67f1
- **メニュー：** `nur_ieren > Defaulter`

## 機能

- **対象の指定** — Animator Controllerを直接指定するか、GameObjectの階層を指定
- **複数ファイルの一括選択** — Animator ControllerやOverride Controllerをドラッグ＆ドロップ、またはオブジェクトフィールドで追加
- **Animator Controllerの自動検出** — 指定した階層内のAnimatorコンポーネントを検索し、全コンポーネントのシリアライズ参照を走査してAnimator Controllerへの参照を検出
- **Write Defaultsの一括切り替え** — 対象のStateをONまたはOFFに変更

## 使い方

1. このリポジトリのファイルをUnityプロジェクト内の `Assets/nur_ieren/Defaulter` に配置してください。
2. `nur_ieren > Defaulter` を開きます。
3. 対象の選択方法を指定します。
   - **ファイル指定** — Animator ControllerまたはAnimator Override Controllerをドラッグ＆ドロップするか、オブジェクトフィールドから直接追加します。
   - **GameObject指定** — GameObjectを指定し、その階層内にあるAnimator Controllerへの参照を検索します。見つかったAnimator Override Controllerは、元となるAnimator Controllerに解決されます。
4. 変更後のWrite Defaultsの値を選択します。
   - `ON にする (1 / true)`
   - `OFF にする (0 / false)`
5. `プレビュー` をクリックし、対象のAnimator Controllerと変更が必要なStateの数を確認します。
6. `一括切り替えを実行` をクリックし、確認画面で実行を確定します。

## 注意事項

- パッケージ内など読み取り専用の場所にあるControllerは変更できないため、プレビューとログにその旨を表示して対象外になります。
- 処理をキャンセルした場合、それ以降の処理は停止しますが、すでに処理されたAnimator Controllerの変更は維持されます。

## 作者

- nur_ieren
- vor_ges

## ライセンス

このプロジェクトは [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0)（SPDX: `PolyForm-Noncommercial-1.0.0`）で提供します。

- 個人利用、趣味、研究、教育機関・非営利団体・公的機関などでの**非営利目的**の利用・改変・再配布が可能です
- 営利目的での利用（会社の業務での利用など）は許可されません
- 再配布する場合は、ライセンスの条件（または上記 URL）と、下記の `Required Notice` の行を付けてください
- OSI の定義する「オープンソース」ではなく、ソース公開型のライセンスです

`Required Notice: Copyright (C) 2026 vor_ges and nur_ieren`
