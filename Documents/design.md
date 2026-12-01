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

---

↓ここからはトラブルシューティング


ごめん、雑だったね。「どこに作るか」を飛ばしてた。結論から言うと、**自作はすべて`Content/Survivors/`の中**に作って、テンプレの素材は一切動かさないよ。

## 置き場所の全体図

テンプレのキャラ素材は`Content/Characters`に、キャラのBPは`Content/ThirdPerson/Blueprints`にある。これらは**触らない**。

```
Content/
 ├ Characters/        ← テンプレのマネキン素材（動かさない）
 ├ ThirdPerson/       ← テンプレのBP類（動かさない）
 ├ LevelPrototyping/  ← テンプレ素材（動かさない）
 └ Survivors/         ← ここに自作を全部置く
     ├ Core/          BP_SurvivorsGameMode
     ├ Characters/    BP_SurvivorPlayer（あとでBP_PlayerStatsComponentも）
     ├ Maps/          Lvl_Survivors
     ├ Data/          E_StatType、DT_Weapons など
     ├ Weapons/  Enemies/  UI/  Animations/
```

## 手順

### 1. フォルダを作る

Content Browserで`Content`を右クリック → **New Folder**で`Survivors`を作り、その中に`Core`、`Characters`、`Maps`、`Data`などを作る。空のフォルダはGitでは記録されないけど、気にしなくていいよ。

### 2. `BP_SurvivorPlayer`（キャラのコピー）

1. `Content/ThirdPerson/Blueprints`を開く。
2. `BP_ThirdPersonCharacter`を右クリック → **Duplicate**。
3. 名前を`BP_SurvivorPlayer`にする。保存先を選べる画面が出たら`Content/Survivors/Characters`を指定する。
4. 出なかった場合は、できた複製を`Survivors/Characters`へ**ドラッグして Move Here**。そのあと`Survivors`フォルダを右クリックして**Fix Up Redirectors in Folder**を実行する。

メッシュやAnimBPは、テンプレ側（`Content/Characters/Mannequins`）を参照したままで問題ないよ。マネキンのアニメは`Content/Characters/Mannequins/Animations`にある。

### 3. `BP_SurvivorsGameMode`

1. `Content/Survivors/Core`を右クリック → **Blueprint Class**。
2. 親クラスの選択で、**All Classes**から`GameModeBase`を探して選ぶ。
3. 名前を`BP_SurvivorsGameMode`にして、ダブルクリックで開く。
4. **Class Defaults** → **Classes** → **Default Pawn Class**を`BP_SurvivorPlayer`にする。
5. Compile → Save。

### 4. レベル

1. **File → New Level…** → **Basic**を選ぶ。
2. 保存先は`Content/Survivors/Maps/`、名前は`Lvl_Survivors`にする。
3. 床がなければ**Cube**を置く。Scaleは(200, 200, 1)、Locationは Z = -50 にすると、上面が高さ0になる。**PlayerStart**は(0, 0, 100)あたりに置く。
4. レベルに`BP_ThirdPersonCharacter`が直置きされてたら削除する。

### 5. World SettingsとMaps & Modes

1. **Window → World Settings**（またはビューポートの歯車メニュー）を開く。
2. **GameMode Override**を`BP_SurvivorsGameMode`にする。これはプロジェクトの既定より優先されるから、テンプレのGameModeと衝突しないよ。
3. **Edit → Project Settings → Maps & Modes**で、**Editor Startup Map**と**Game Default Map**を`Lvl_Survivors`にする。

### 6. 動作確認

`BP_SurvivorPlayer`の`Event BeginPlay`に`Print String`（"Survivor Player spawned"）を一時的に置いて、Playで画面に出れば成功。確認できたらノードは消していいよ。

## コミット

- Content側は、エディタの**Submit Content**でいい。
- Project Settingsを変えると`Config/DefaultEngine.ini`も変わる。**Submitのダイアログに出なかったら、git側（コマンドやGitHub Desktop）でコミット**してね。
- 例：`git commit -m "M0: Survivors folders, player, gamemode, level"`
- そのあと、前に言った確認コマンド（`git status -sb`）でpush漏れがないか見ておこう。

これで`M0`の土台ができるよ。次は前に書いたSpring Armの設定と、ワールド軸の移動に進めるね。

**結論：流用していいよ。** ただし、**元の`Lvl_ThirdPerson`は触らずに、コピーして使う**のが条件。テンプレ素材を動かして壊れたばかりだからね。しかも、**グリッド模様の床は、実はヴァンサバ系に向いてる**の。見下ろしで走るとき、床に模様がないと「動いてる感」が出ないから、模様つきの床が最初からあるのは大きな利点だよ。

| 方法 | 良い点 | 注意点 |
|---|---|---|
| **`Lvl_ThirdPerson`をコピー（推奨）** | 床・照明・PlayerStartがそろってる。グリッドの床で移動感がわかる | 坂や段差など、いらないジオメトリを消す |
| 新規Basicレベル | 余計なものがない | 床が無地で、移動感が出にくい |

## 手順

「複製」だと保存先の指定が分かりにくいから、**名前を付けて保存**でやるのが確実だよ。

1. `Lvl_ThirdPerson`をダブルクリックで開く。**何も変更しないこと。**
2. **File → Save Current Level As…**
3. 保存先を`Content/Survivors/Maps/`、名前を`Lvl_Survivors`にして保存する。ここから先は、コピーのほうを編集してるはず。タイトルバーのレベル名を確認してね。
4. コピーのレベルで、**Outlinerを見ながらいらない物を削除**する。
   - 坂、階段、段差などのジオメトリ
   - 物理シミュレーションするキューブ
   - 直置きの`BP_ThirdPersonCharacter`（あれば）
   - NavMeshBoundsVolume（使わないから、あっても消してOK）
5. 残すもの：**床、PlayerStart、照明、スカイ類**。床が狭ければ、X・Yのスケールを大きく広げる（広げたときに模様が伸びたら教えてね）。
6. 前に書いたとおり、**World SettingsのGameMode Override**を`BP_SurvivorsGameMode`にして、Maps & Modesのスタートマップを`Lvl_Survivors`にする。

元の`Lvl_ThirdPerson`は残しておけば、テンプレの動作を比べたいときにも使えるよ。

Save Asのあと、念のため`git status -sb`で`Content/Survivors/Maps/Lvl_Survivors.umap`が増えて、元のレベルに変更が出てないか確認してね。

**結論：その状態は正しくない。** 正しくはWASDで動いて、マウスで視点も回る。どちらも動かないのは、**入力（Input Mapping Context）が登録されてない**サインだよ。

## 原因の候補と直し方

UE5.6のThird Personテンプレでは、`BP_ThirdPersonPlayerController`の中にAdd Mapping Contextのノードがあるという報告がある。テンプレのGameModeが、そのPlayerControllerを指定してるんだと思う。自作の`BP_SurvivorsGameMode`はPlayer Controller Classを空のままにしてたから、**入力が登録されないまま**になってる可能性が高い。GameModeを自作に変えると入力が全部消える、という同じ症状の報告もあるよ（PlayerController側でIMC_Defaultを設定して直した）。

直す手順：

1. `Content/ThirdPerson/Blueprints`の`BP_ThirdPersonPlayerController`を**開いて確認だけ**する。Event Graphに`Add Mapping Context`があれば、原因はほぼ確定。
2. それを右クリック → **Duplicate**して、`Content/Survivors/Core`に`BP_SurvivorsPlayerController`として置く。複製のダイアログが出なければ、ドラッグで移動して**Fix Up Redirectors in Folder**を実行する。
3. `BP_SurvivorsGameMode`を開く → **Class Defaults** → **Classes** → **Player Controller Class**を`BP_SurvivorsPlayerController`にする。
4. Compile → Save → Play。

これで動かなければ、次を見てね。

- `Add Mapping Context`がPlayerController側になくて、`BP_SurvivorPlayer`のEvent Graph（BeginPlay）にあるなら、別の原因。教えてね。
- World SettingsのGameMode Overrideが`BP_SurvivorsGameMode`になってるか。

## Spring Armの設定（どこで何をやるか）

1. Content Browserで`Content/Survivors/Characters/BP_SurvivorPlayer`を**ダブルクリック**して、Blueprint Editorを開く。
2. 左上の**Componentsパネル**で、Spring Armを選ぶ。テンプレだと`CameraBoom`という名前で、その下に`FollowCamera`がぶら下がってるよ。
3. 右の**Detailsパネル**の上にある検索欄に、設定名を入れて探すのが速い。

| 設定名 | Detailsでのカテゴリ | 値 |
|---|---|---|
| Rotation | Transform | **Y（Pitch）= -60**、X・Zは0 |
| Target Arm Length | Camera | 1500 |
| Use Pawn Control Rotation | Camera Settings | **OFF** |
| Inherit Pitch / Yaw / Roll | Camera Settings | すべて**OFF** |
| Do Collision Test | Camera Collision | **OFF** |
| Enable Camera Lag | Lag | OFF |

4. 設定したら**Compile → Save**してから、Playで確認する。

Rotationの欄はX（Roll）、Y（Pitch）、Z（Yaw）の順に並んでいるよ。**Yを-60にする**ので間違えないでね。

これでカメラは固定の見下ろしになって、マウスで視点が回らなくなる（狙いどおり）。ただ、移動はまだテンプレの「カメラ基準」のままだから、画面の上と進む方向がズレるよ。次のステップのワールド軸移動で直すね。

動いたら教えて！

**カメラは手動で調整していいよ。** 離れて見えるのは、Target Arm Lengthを1500にしたせいで、不具合じゃないから大丈夫。

| 調整したいこと | 触る場所（BP_SurvivorPlayer → CameraBoom） | 目安 |
|---|---|---|
| 近づけたい／離したい | Target Arm Length | 800〜1500 |
| 見下ろしの角度 | Rotation の Y（Pitch） | -50〜-70 |
| 主人公が画面の中心からずれる | Target Offset（Z） | 少しずつ |

変えたら**Compile → Playで確認**を繰り返してね。ヴァンサバ系は敵が見える範囲が大事だから、主人公が小さすぎない程度に、少し遠めがおすすめだよ。

## 3. ワールド軸移動

テンプレの移動は、コントロール回転（マウスで回す向き）を基準にしている。うちはカメラが回らないから、固定カメラのゲームでは、方向の入力に「ワールド基準の値」を使うのが定番だよ。`Add Movement Input`はワールド空間の方向ベクトルに、Scale Valueを掛けて入力するノードだから、方向を固定の値にしてしまえばいいの。

UEの座標は **X＝画面の上（前）、Y＝画面の右、Z＝上** だよ。

### 手順

1. `BP_SurvivorPlayer`を開いて、**Event Graph**タブを開く。
2. `IA_Move`のイベントノードを探す。IA_Moveにはボタンが押されたときに動くTriggeredイベントがある。
3. その先のノードを見る。テンプレによっては、`Move`という**関数**にまとまってることがある（First Personテンプレがそうだよ：Moveノードをダブルクリックすると中のロジックが見える）。そのときは、ダブルクリックして中を開く。
4. `Get Control Rotation`、`Break/Make Rotator`、`Get Forward Vector`、`Get Right Vector`のノードを**選んで削除**する。
5. 次の形に組み直す。

```
[IA_Move (Triggered)]
   │  Action Value（Vector2D）→ 右クリックで Split Struct Pin → X と Y
   ▼
[Add Movement Input]  World Direction = (1, 0, 0)   Scale Value = Y
   ▼
[Add Movement Input]  World Direction = (0, 1, 0)   Scale Value = X
```

- World Directionのピンは、ノードの値欄に**数値をそのまま入力**できる（X=1、Y=0、Z=0など）。
- 実行ピン（白い線）は、`Triggered`→1個目→2個目の順に1本でつなぐ。
- `IA_Look`と`IA_Jump`のイベントノードは、**選んでDelete**する（Spaceでジャンプしなくなる）。

### 確認

Playして、**Wで画面の上、Dで画面の右**に動けばOK。

| 症状 | 原因 |
|---|---|
| Wを押すと横に行く | CameraBoomのRotation Z（Yaw）が0じゃない |
| 上下が逆 | Scale ValueのつなぎがX/Yで入れ替わってる |
| 動かない | 入力が入ってない（前の`PlayerController`の話を確認） |

## 4. 向きの制御

キャラの向きを進行方向に合わせる設定だよ。

1. `BP_SurvivorPlayer`の**Components**パネルで、`Character Movement`（CharacterMovementComponent）を選ぶ。
2. 右の**Details**の検索欄に、設定名を入れて探す。

| 設定名 | 値 | 場所 |
|---|---|---|
| Orient Rotation to Movement | **ON** | Character Movement (Rotation Settings) |
| Use Controller Desired Rotation | **OFF**（テンプレ既定のまま） | 同上 |
| Rotation Rate | **Zを720** | 同上 |
| Max Walk Speed | **600** | Character Movement: Walking |

3. 上部ツールバーの**Class Defaults**を押して、Detailsで`Use Controller Rotation Yaw`が**OFF**か確認する。進行方向に向かせるなら、Use Controller Rotation Yaw＝OFF、Orient Rotation to Movement＝ONの組み合わせだよ。

**Rotation Rateは、X・Y・Zのうち「Z」が左右の向き（Yaw）。** ここが0だと向きが変わらないから、必ず確認してね。Yawの値が0になっていて回転しなかった例がある。キャラの回転速度はZ軸を調整するのが基本だよ。

## 動作確認チェック

- [ ] W/A/S/Dで、画面の上/左/下/右に動く
- [ ] 動く向きにキャラが体を向ける
- [ ] 斜めに動いても速くならない
- [ ] マウスを動かしても視点が変わらない
- [ ] Spaceを押してもジャンプしない

これが全部通ったら、**M0のカメラと移動は完成**だよ。コミットして`M0`タグを打とう。うまくいかなかった項目があれば、症状を教えてね。
