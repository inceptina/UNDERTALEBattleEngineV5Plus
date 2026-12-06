# UNDERTALE Battle Engine V5+ — Changes from V5

[日本語](#日本語) · [English](#english)

## 日本語

V5+は、初代V5のブロックやサンプル戦闘を残しつつ、当たり判定、戦闘枠、コマンド、テキスト、戦闘の再開まわりを中心に手を入れた版です。

V5から自作戦闘を移す場合は、特に高速で動く骨、複数の枠や仕切りを組み合わせた場面、表示中に内容が変わるACT / ITEMメニューを確認してください。

### 攻撃・当たり判定・ダメージ

| 対象 | 初代V5 | V5+ |
| --- | --- | --- |
| 高速・回転する通常骨 | 描画した位置だけで接触判定していたため、フレーム間だけソウルと重なる骨は抜けることがありました。 | 前後の姿勢から途中の位置も調べます。相対移動、角度、倍率も考慮するため、横切る骨や回転骨の取りこぼしが減っています。 |
| 通常接触ダメージ | 攻撃側がメッセージを送り、HP側で被弾処理していました。 | 接触したフレーム内で敵ターン、生存、無敵時間を確認してHP / KR / 無敵時間を更新します。同じ描画フレームでの通常接触ダメージは最大1回です。青・橙骨はそのフレームの方向キー入力を使います。 |
| HP / KR / 特殊ダメージ | 被弾、斬撃、赤ダメージ、回復で境界処理が分かれていました。 | 関連する処理を揃え、HPとKRの合計が最大HPを超えないようにしています。戦闘終了後に古いHP処理が残らないよう停止処理も追加しました。 |
| 攻撃入力・画面外判定 | 極端な値やカメラ変換を十分に考慮しない処理がありました。 | 数値入力のチェックを増やし、画面外判定ではカメラ、揺れ、拡大率、枠追従、攻撃サイズを考慮します。通常骨には出現後40フレームの猶予があります。 |
| fdy / EaseBone | 作業用リストや補間処理に依存していました。 | fdyの予約データを他の攻撃処理から分離しました。速度0や空欄は即時移動として扱います。EaseBoneはX、Y、角度、倍率、コスチューム、色をそれぞれ独立して進めます。 |

通常骨の判定は完全な連続衝突判定ではありません。候補を絞ったうえで途中の姿勢をサンプリングし、TurboWarpの接触判定で確認しています。

中間判定は骨1体につき最大24回、1描画フレーム全体で最大192回です。共有枠のうち128回を各候補の初回判定、残り64回を追加判定に使います。端点判定は別です。

そのため、非常に細い骨が高速で抜ける場合や、接触候補が一度に集中した場合は取りこぼすことがあります。コスチューム切り替えをまたぐ区間や極端な値でも中間判定は制限されます。

### ソウル・戦闘枠・足場

| 対象 | 初代V5 | V5+ |
| --- | --- | --- |
| 矩形・丸枠・仕切りの併用 | 順番に補正した結果、後の補正で先に満たした境界から外れることがありました。 | 有効な矩形、丸枠、最大2本の仕切りをまとめて見て、成立する位置を探します。成立位置がない場合は最後に有効だった位置を使います。 |
| 移動・回転する仕切り | 現在位置だけで押し戻していたため、短時間で横切って戻る動きを見逃すことがありました。 | 前後の相対位置を比較し、回転も最大5°刻みで確認します。途中だけ接触するケースまで完全に拾うわけではありません。 |
| 反転と枠移動 | 丸枠や仕切りを使ったとき、反転位置と当たり判定がずれる場合がありました。 | 有効範囲を計算して、ソウル本体と当たり判定が同じルールで動くようにしています。 |
| 青ソウル・叩きつけ・リフト | 着地や足場接触が、その後の枠補正と食い違う場合がありました。 | 補正後の座標でもう一度接地を見ます。足場の移動や削除時の接触状態も描画フレーム単位で管理します。叩きつけ要求も識別するようにしました。 |

### FIGHT / ACT / ITEM / MERCY

| コマンド | 初代V5 | V5+ |
| --- | --- | --- |
| FIGHT | ゲージ開始後も共有中の選択状態を参照していました。 | ゲージ開始時の対象とメニュー世代を保存し、命中、MISS、アニメーション、ターン移行時にまだ有効か確認します。敵HPバー用の背景コスチュームも追加しました。 |
| ACT | 表示中の敵・選択肢リストをそのまま参照していました。 | 表示時の内容を記録し、確定時に対象や範囲を確認します。2列3行のメニューは選択位置に合わせてスクロールします。 |
| ITEM | 表示、回復、削除が現在の共有リストに依存していました。 | 表示時のアイテム名と効果を記録し、確定時に同じ内容か確認します。回復と消費をまとめて確定し、表示には実際に増えたHPを使います。 |
| MERCY | 見逃し判定と、その後の状態変更が別々に進んでいました。 | 生存中かつ見逃し可能な敵だけを対象にし、待機後にもターン、HP、メニュー世代、敵状態を確認します。 |

独自スクリプトからコマンド系メッセージを送る場合も、戦闘中・生存中・正しいターンであることが前提です。古いメニューや戦闘に属するメッセージは無視されることがあります。

### テキスト・戦闘切り替え・クローン

- **テキスト表示**  
  V5では本文と文字位置を共有していたため、表示が重なったり中断されたときに状態が混ざりやすい作りでした。V5+では表示要求ごとに番号を持たせ、通常の消去と戦闘切り替え時の全消去を分けています。ITEM結果から本文へ戻る処理も整理しました。

- **文字とクローン上限**  
  `jps` 指定時の濁点・半濁点を処理し、インライン装飾の途中で文字列が終わった場合も止まるようにしています。予定した文字クローン数と実際に起動した数も確認します。クローン上限そのものを回避する機能ではないため、他の攻撃などでクローンを大量に使っている場合は文字が欠けます。

- **戦闘開始・終了・再開**  
  V5では各スプライトが開始メッセージを受けて個別に動き始めていました。V5+では先に初期化を行い、それが終わってから開幕処理へ進みます。開始、死亡、終了、敵ターン切り替え時に古い判定やメニュー状態を無効化し、前の戦闘のクローンや文字、足場状態が残りにくくしています。

- **敵と画面効果**  
  サンズの叩きつけアニメーション処理を整理し、敵本体と描画クローンの役割を分けました。消滅演出は進行状態をクローン側に持たせています。暗転は画面中心基準で描画できるようにし、カメラ移動の影響を受けにくくしました。HPバーの色変更も既存クローンへ反映されます。

### その他

- 戦闘設定を作り直すときに敵Y座標のずれリストを空にします。
- 戦闘開始時に音量とピッチを戻します。
- 戦闘結果へ入るとターン状態を終了に切り替えます。
- 枠や攻撃座標へ非数値が入った場合のチェックを追加しました。
- ソウル描画では無限大やNaNの座標を描画しないようにしています。
- ACT / ITEMの項目数が変わった場合、選択位置と表示範囲を調整します。
- 既存のキー操作や内蔵戦闘はそのまま残しています。

### 処理負荷・互換性・編集時の注意

**処理負荷**

一部の座標変換、入力処理、三角関数計算、描画設定更新は軽くしています。一方で、高速で動く通常骨は途中の姿勢を追加で確認するため、V5より判定回数が増える場合があります。

最終配布版と初代V5を同条件でFPS比較したわけではないので、全体として高速化したとは言い切れません。

**互換性**

初代V5のカスタムブロック84件は、所属スプライト、名前、引数順、引数名、既定値を確認しています。初代のメッセージ73件も残しています。

既存APIの形はなるべく維持していますが、入力チェック、当たり判定、回復、ターン処理には意図的な変更があります。V5から移す場合は、元プロジェクトのコピーで確認することをおすすめします。

**編集**

TurboWarpで開き直したときに壊れやすかった接続を整理しています。V5+で追加した変数、メッセージ、カスタムブロックには `[+] ` が付いています。

最終配布版ではスクリプト位置やブロックIDも変わっています。大きいスプライトではスクリプトが離れた場所に置かれていることがあるため、ズームアウトやスプライト切り替えを使ってください。

ブロックIDを直接参照する外部ツールを使っている場合は、そのままでは合わない可能性があります。

**動作環境**

両版ともスプライト／ステージは17対象です。Pen、Tween、Stretch、Deltatimeを使用します。

配布SB3は640×480、60 FPS、クローン上限なし、画面外移動、制限解除、HQ Penを前提にしています。HQ Penと画面外移動を同時に使うと、環境やウィンドウサイズによって全画面表示で戦闘枠が消えることがあります。

Scratch公式エディターでは動作確認していません。

### 比較に使ったもの

初代V5の `project.json` と、配布用 `UNDERTALE_Battle_Engine_V5_Plus.sb3` 内の `project.json` を比較しています。

定義、実際の呼び出し元、変数、メッセージ、素材参照を確認し、過去の回帰テストや実描画の記録も補助的に使いました。

TurboWarpでのブロック復元、TEST戦の勝利から停止まで、サンズ戦の開幕から初回攻撃後にコマンドへ戻るところまでは、最終配布版より前の検証済みビルドで確認したものです。最終SB3で同じ実プレイ検証やFPS計測をやり直したわけではありません。

| JSON上の件数 | 初代V5 | V5+ |
| --- | ---: | ---: |
| ブロックオブジェクト | 9,068 | 20,622 |
| トップレベルスクリプト | 324 | 433 |
| カスタムブロック定義 | 84 | 158 |
| メッセージ | 73 | 90 |
| 変数／リスト | 164／66 | 563／89 |
| ユニークな素材参照 | 763 | 764 |

ブロック数には保存形式の違いも含まれます。素材差分は敵HPバーの背景画像1点です。攻撃側に追加した被弾音は既存の音源を参照しています。

配布ファイルの確認には [SHA-256ファイル](UNDERTALE_Battle_Engine_V5_Plus.sb3.sha256) を使えます。

## English

V5+ keeps the original V5 blocks and sample battles, but rewrites a number of systems around collision, battle boxes, commands, text, and restarting battles.

If you are moving an existing V5 battle over, the main things to test are fast bones, combinations of boxes and dividers, and ACT / ITEM menus that change while they are open.

### Attacks, collision, and damage

| Area | Original V5 | V5+ |
| --- | --- | --- |
| Fast or rotating normal bones | Collision was checked at the drawn position, so contact that only happened between frames could be missed. | Previous and current poses are used to test intermediate positions. Relative movement, angle, and scale are taken into account, which reduces missed hits from crossing or rotating bones. |
| Normal contact damage | Attack scripts sent a message and the HP sprite handled the hit. | The attack script checks the turn, player state, and invulnerability and applies HP / KR / invulnerability changes in the same frame. Normal contact damage is capped at one hit per draw frame. |
| HP / KR / special damage | Boundary handling was spread across several damage and healing paths. | Related paths now use the same limits so HP + KR stays within max HP. Old HP work is also stopped when the battle ends. |
| Attack inputs and offscreen cleanup | Some paths did not fully handle unusual values or camera transforms. | More numeric checks were added. Offscreen cleanup now considers camera position, shake, scale, box following, and attack size. Normal bones keep a 40-frame grace period after spawning. |
| fdy / EaseBone | Both depended on shared working data and interpolation behavior. | fdy reservations are separated from other attack scratch data. Zero or blank speed applies the target pose immediately. EaseBone tracks X, Y, angle, scale, costume, and color separately. |

Normal-bone collision is still approximate rather than fully continuous.

The engine narrows down possible contacts, samples intermediate poses, then uses TurboWarp's contact check. Each bone gets up to 24 intermediate samples, with a shared limit of 192 per draw frame. Of those, 128 are reserved for first checks and 64 for extra checks. Endpoint tests use a separate allowance.

Very thin bones moving at high speed, large groups of collision candidates, costume changes between frames, and extreme inputs can still produce misses.

### SOUL, battle boxes, and platforms

| Area | Original V5 | V5+ |
| --- | --- | --- |
| Rectangles, circles, and dividers together | Sequential corrections could push the SOUL back outside a boundary that was already satisfied. | Active rectangle, circle, and up to two divider constraints are considered together. If no valid position exists, the last valid position is kept. |
| Moving or rotating dividers | Correction mainly used the current pose, so a divider could cross and return within one frame without being noticed. | Previous and current relative positions are compared, and rotation is sampled in steps of up to 5°. Brief contacts between samples can still be missed. |
| Mirroring and box movement | The mirrored SOUL position and visible hit area could disagree with circular or divider constraints. | Both now use the same valid range and projection rules. |
| Blue SOUL, slams, and lifts | Landing or platform contact could disagree with later box correction. | Grounding is checked again after correction. Platform movement/removal is tracked per draw frame, and slam requests are given their own IDs. |

### FIGHT / ACT / ITEM / MERCY

| Command | Original V5 | V5+ |
| --- | --- | --- |
| FIGHT | The timing bar and later hit logic kept reading shared live selection state. | The target and menu generation are recorded when the bar starts, then checked again for hit, miss, animation, and turn changes. An enemy HP bar background costume was also added. |
| ACT | The menu and execution used mutable enemy and option lists directly. | The displayed target and options are saved and rechecked on confirmation. The 2-column, 3-row menu scrolls to keep the selected row visible. |
| ITEM | Display, healing, and removal depended on the current shared lists. | The displayed item and effect are saved and checked again on confirmation. Healing and item removal are committed together, and the message uses the actual HP gained. |
| MERCY | Eligibility and the later state change were handled separately. | The enemy must still be alive and spareable, and the turn, HP, menu generation, and enemy state are checked again after the wait. |

Custom battle scripts that send command broadcasts still need a live battle, a living player, and the correct turn. Messages from an old menu or an old battle may be ignored.

### Text, battle transitions, and clones

- **Text**  
  V5 shared dialogue text and cursor state, which made overlapping or interrupted text easy to mix together. V5+ gives queued requests their own IDs and separates normal clearing from full clearing during battle/menu transitions. ITEM result text recovery was also cleaned up.

- **Characters and clone limits**  
  The `jps` path handles voiced and semi-voiced kana, and inline formatting now stops cleanly if the string ends early. The engine also compares requested character clones with the ones that actually started. This does not bypass clone limits, so text can still lose characters if attacks or other systems fill the clone pool.

- **Starting, ending, and restarting battles**  
  V5 sprites reacted to the start broadcast independently. V5+ performs a reset first and waits for it to finish before the opening starts. Starting, dying, ending, and changing enemy turns invalidate older collision/menu state so clones, text, and platform state are less likely to leak into the next battle.

- **Enemies and screen effects**  
  Sans slam animation handling was cleaned up, and controller/render-clone roles were separated. Fade progress is stored on enemy clones. Blackout drawing can be screen-centered so camera movement affects it less. Existing HP bar clones also pick up color changes.

### Other changes

- Rebuilding battle settings clears the enemy Y-offset list.
- Battle start restores volume and pitch.
- Entering the result screen ends the active turn state.
- Box and attack coordinates now reject invalid numeric input.
- SOUL drawing avoids infinite or NaN positions.
- ACT / ITEM selection and visible ranges are adjusted if the number of choices changes.
- Existing controls and built-in sample battles are still kept.

### Performance, compatibility, and editing notes

**Performance**

Some camera projection, input handling, trigonometry, and drawing updates were simplified. On the other hand, moving normal bones may require more collision checks than V5 because intermediate poses are tested.

There was no same-device, same-battle benchmark between the final V5+ build and original V5, so this is not a claim that V5+ is generally faster.

**Compatibility**

All 84 original custom block definitions were checked for sprite scope, name, argument order, argument names, and defaults. The original 73 broadcasts are still present.

The public shape of the old API is mostly kept, but input validation, collision behavior, healing, and turn handling intentionally differ in places. Test a copy of your own battle before replacing the original.

**Editing**

Connections that TurboWarp had trouble restoring were rearranged. Variables, broadcasts, and custom blocks added in V5+ use the `[+] ` prefix.

Script positions and saved block IDs also changed in the final build. Some large sprites have scripts placed far apart, so zooming out or switching sprites may be useful.

External tools that rely on individual block IDs will need to be checked.

**Environment**

Both versions have the same 17 targets and use Pen, Tween, Stretch, and Deltatime.

The distributed SB3 is set up for 640×480, 60 FPS, unlimited clones, offscreen movement, removed miscellaneous limits, and HQ Pen. With HQ Pen and offscreen movement enabled together, the battle box can disappear in fullscreen on some devices or viewport sizes.

The official Scratch editor has not been tested.

### What was compared

The comparison used the original V5 `project.json` and the `project.json` inside `UNDERTALE_Battle_Engine_V5_Plus.sb3`.

Definitions, callers, variables, broadcasts, and asset references were checked. Older regression tests and rendered-play records were also used as supporting material.

TurboWarp block restoration, the TEST battle through victory/stop, and the Sans battle from the opening through the first attack and back to commands were recorded on a verified build before the final release file. Gameplay and FPS measurements were not rerun on the final SB3.

| Serialized count | Original V5 | V5+ |
| --- | ---: | ---: |
| Block objects | 9,068 | 20,622 |
| Top-level scripts | 324 | 433 |
| Custom block definitions | 84 | 158 |
| Broadcasts | 73 | 90 |
| Variables / lists | 164 / 66 | 563 / 89 |
| Unique asset references | 763 | 764 |

Block counts also include differences in how the project was saved. The one extra unique asset is the enemy HP bar background image. The hurt sound added to the attack sprite points to an existing audio asset.

Use the [SHA-256 file](UNDERTALE_Battle_Engine_V5_Plus.sb3.sha256) if you need to verify the distribution file.
