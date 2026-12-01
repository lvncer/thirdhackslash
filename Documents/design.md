**結論：M0は「見下ろしカメラ」「ワールド軸の移動」「向きの制御」の3つだけ。** Third Personテンプレを複製して設定を変えるのが中心で、ノードはほとんど触らないよ。1〜2日で終わる想定。そのあとに、`E_StatType`と`BP_PlayerStatsComponent`の骨組みを作る（これが今日の山場）。上半身ブレンドは、M0に入れると重いからM1の段階Cに移すね。

私の手元はUE未接続だから、ノード名や設定名はUE5標準の呼び名で書くよ。テンプレのバージョンで画面が違ったら教えてね。

## 0. フォルダと命名

```
Content/Survivors/
 ├ Core/  Characters/  Weapons/  Enemies/  Data/  UI/  Animations/
```

| 種類 | 接頭辞 | 例 |
|---|---|---|
| Blueprint | `BP_` | `BP_SurvivorPlayer` |
| Enum / 構造体 | `E_` / `S_` | `E_StatType` |
| DataTable | `DT_` | `DT_Weapons` |
| Widget | `WBP_` | `WBP_LevelUp` |
| Anim BP / Montage | `ABP_` / `AM_` | `AM_SwordSlash` |

## 1. プロジェクト準備

1. Third Personテンプレで新規プロジェクトを作る。
2. `BP_ThirdPersonCharacter`を複製して`BP_SurvivorPlayer`にする。テンプレ本体は残しておく。
3. `BP_SurvivorsGameMode`（Game Mode Base）を作って、Default Pawn Classを`BP_SurvivorPlayer`にする。
4. レベルのWorld Settingsで、GameMode OverrideをこのGameModeにする。床は広い平面を置くだけでいいよ。NavMeshは使わないから不要。

## 2. 見下ろしカメラ（`BP_SurvivorPlayer`のSpring Arm）

| 項目 | 値 | 理由 |
|---|---|---|
| Use Pawn Control Rotation | **OFF** | マウスでカメラが回らないように |
| Inherit Pitch / Yaw / Roll | **すべてOFF** | キャラが回ってもカメラは回さない |
| Rotation（Y=Pitch） | **-60**（X, Zは0） | 見下ろし角度 |
| Target Arm Length | 1500前後 | 遠いほど敵が見える。あとで調整 |
| Do Collision Test | **OFF** | 壁にカメラが押されない |
| Enable Camera Lag | OFF | まずは素直な挙動で |

Inheritをすべて切ると、Spring Armが自分のRotation値をそのままワールド回転として使ってくれる。これでカメラは常に+X方向を向いて、画面の上が+Xになるよ。

## 3. ワールド軸移動

テンプレのIA_Moveの処理は「コントロール回転基準」だから、**ワールド軸基準に置き換える**。

```
IA_Move (Triggered)
  ├─ ActionValue.Y ─→ Add Movement Input( World Direction = (1,0,0), Scale = Y )
  └─ ActionValue.X ─→ Add Movement Input( World Direction = (0,1,0), Scale = X )
```

- Wが画面の上、Dが画面の右に対応する。
- ジャンプ（IA_Jump）とカメラ操作（IA_Look）のノードは外していい。
- 画面基準の移動は、Robotron（1982）やGauntlet（1985）の頃から変わらない基本の操作系だよ。

## 4. 向きの制御

`Character Movement`の設定はこうする。

| 項目 | 値 |
|---|---|
| Orient Rotation to Movement | ON |
| Use Controller Rotation Yaw（Class Defaults） | OFF |
| Rotation Rate（Z） | 720以上 |
| Max Walk Speed | 600（あとで翼で変える） |

**ナイフの発射方向は`Get Actor Forward Vector`で取れる。** 止まってもキャラは最後の向きのままだから、別の変数を作らなくていいよ。回転が遅いと発射方向がズレるから、Rotation Rateは高めにしておこう。

## 5. 動作確認と、よくある詰まり

- [ ] Wで画面の上、Dで画面の右に動く
- [ ] 斜めでも速くならない
- [ ] 止まると待機、動くと歩行アニメになる
- [ ] 走ってもカメラが回らない／ガタつかない
- [ ] `stat unit`でFPSのベースラインを控えた（空のレベルで）

| 症状 | 原因 |
|---|---|
| カメラがキャラと一緒に回る | Inherit Yawが残ってる |
| 移動方向が斜めにズレる | カメラのYawが0じゃない、またはコントロール回転基準のままになってる |
| 壁際でカメラが寄る | Do Collision TestがON |

## 6. データ土台（M0のおまけ）

**`E_StatType`**（Enumerationで作成）。**新しい値は末尾に追加するだけ**にして、並べ替えや削除はしないでね。壊れやすいから。

| 値 | 用途 | M0で使う？ |
|---|---|---|
| MoveSpeed | 翼 | ☆ |
| Cooldown | 空白の書 | ☆ |
| Area | ロウソク | ☆ |
| Amount | 複写の輪 | ☆ |
| Might | 攻撃力 | ☆ |
| MaxHP / ProjectileSpeed / Duration / Magnet | 将来用 | |

**`BP_PlayerStatsComponent`**（Actor Component）を作って、`BP_SurvivorPlayer`に追加する。

| 種類 | 名前 | 内容 |
|---|---|---|
| 変数 | `BaseStats` | `Map<E_StatType, float>` |
| 変数 | `PassiveBonus` | `Map<E_StatType, float>`（パッシブ加算値の合計） |
| 変数 | `FinalStats` | `Map<E_StatType, float>` |
| 関数 | `InitBaseStats` | 倍率系（Cooldown・Area・Might・MoveSpeed）は**1.0**、Amountは**0**でAdd |
| 関数 | `RecalculateFinalStats` | BaseStatsのキーをForEachで回し、`Final = Base + PassiveBonus（なければ0）`をFinalStatsにAdd |
| 関数 | `GetStat` | キーで`Find`して値を返す。見つからなければ0 |
| Event Dispatcher | `OnStatsChanged` | 再計算後に呼ぶ |

Mapの`Add`は同じキーがあると**値を上書き**してくれるから、更新にもそのまま使えるよ。

**スモークテスト**（ここまで動けばデータ土台はOK）：

1. `BeginPlay`で`InitBaseStats`→`RecalculateFinalStats`を呼ぶ。
2. キャラ側で`OnStatsChanged`にバインドして、`Max Walk Speed = 600 × GetStat(MoveSpeed)`にする。
3. 数字キー1を押すと`PassiveBonus[MoveSpeed] += 0.1`→`RecalculateFinalStats`が走る。
4. 押すたびに速くなって、`Print String`で値が見えればOK。

M3では、この`PassiveBonus`をDT_Passivesから組み立てるだけで済むよ。武器側は何も変わらない。

## 次の一手

M0が終わったら、M1の剣（段階A：固定Delayで判定）に進むよ。そのとき必要になるから、Mixamoで候補の横斬りモーションを1〜2個選んでおいてね。

この手順、後で見返せるようにドキュメントにまとめようか？

**結論：Third Person（Variant＝None）でいいと思う。** 記事のAnimBP（マネキンの待機・歩行）と、さっきのM0の手順をそのまま使えるのが一番大きいよ。ただ、Twin Stickは気になる候補だから、別プロジェクトで覗いてみるのをおすすめするね。

## 各テンプレの中身

- VariantはUE5.6で入った新機能で、First Person、Third Person、Top Down、Vehicleのテンプレに付いている。FPSでArena Shooterを選んだときと同じドロップダウンだよ。
- Third Personには、標準のほかにCombat、Platforming、Side Scrollerのvariantがあり、標準を使うならVariantでNoneを選ぶ。
- Top Down（None）は、マウスをクリックしたまま押し続けてキャラを動かす方式。俯瞰カメラは最初からあるけど、WASD操作にするなら入力を書き換えることになるから、M0の手間はあまり減らないと思う。
- Top Downの**Twin Stick**は、二軸のエイムと移動、簡単なAI敵、爆弾と射撃、アリーナマップが入っている。敵はプレイヤーを追いかけてくるし、倒せる。キャラ・コントローラ・ゲームモードは`Content/Variant_TwinStick/Blueprints`に入っている。
- Top Downの**Strategy**は、グリッド移動のシステムだから合わない。
- Third Personの**Combat**は、素手のコンボ攻撃やAI敵などが入っている。剣の振り方を考える参考にはなるかも（中身は私も未確認）。

Twin Stickは、Robotron（1982）から続く「移動＋エイム」の系譜だよね。ヴァンサバは、そのエイム用の2本目のスティックを自動攻撃に置き換えたものと見ると、かなり近いと思う。

## 判断

| 候補 | M0の手間 | 記事の流用 | 総合 |
|---|---|---|---|
| **Third Person（None）** | カメラと移動を調整 | ◎ | **◎ 本番に採用** |
| Top Down（None） | 入力を書き換え | ？ | △ |
| Top Down＋Twin Stick | 流用できるが削る物が多い | ？（キャラがマネキンか未確認） | ○ 覗く価値あり |
| Third Person＋Combat | 戦闘系を削る | ◎ | △ 参考用 |

私のおすすめの進め方はこう。

1. **本番は Third Person（None）で作る。**
2. 勉強用に、**Twin StickとCombatを別プロジェクトで10〜15分だけ**触る。「中身を読むだけ」にして、本番には混ぜない。Twin Stickは敵の追跡処理、Combatは攻撃の作りが参考になりそう。
3. Variantは5.6以降の機能だから、UEのバージョンが5.5以前だとドロップダウン自体がないよ。

記事のチュートリアルが使ってるテンプレは何だった？Third Personなら、これで確定だね。
