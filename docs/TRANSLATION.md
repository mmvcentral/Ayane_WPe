# Translation Table

This document contains the original Japanese text and English translations for all comments found in the Ayane WP character source files. Files use Shift-JIS encoding.

---

## Creator / Attribution

| Original (Japanese) | English |
|---------------------|---------|
| アッキン | Akkin (creator pen name) |

---

## Ayane_WPe.def

| Original (Japanese) | English |
|---------------------|---------|
| ここにキャラ説明を書いてください | Please write character description here |
| キャラの名前 | Character name |
| 表示されるキャラの名前 | Displayed character name |
| キャラの更新日付 | Character update date |
| キャラの製作者名 | Character creator name |
| 一緒にいるキャラのパレット | Default palettes for character |
| キャラのコマンド | Character commands |
| キャラのコントローラ | Character controller |
| 共通に | Common (shared) |
| キャラの絵 | Character sprites |
| キャラの動き | Character animations |
| キャラの音 | Character sounds |
| キャラの色（最大１２個） | Character colors (max 12) |

---

## config.cns

| Original (Japanese) | English |
|---------------------|---------|
| 地味KO on/off | KO display on/off |
| 地味on | KO on |
| 地味off | KO off |

---

## power.cns

| Original (Japanese) | English |
|---------------------|---------|
| パワー充填 | Power charge |
| 地味充填 | Power charge (subtle) |
| まずコントローラを押したらこのステージに入り、そして充填がパワーを充填します。 | First press the controller to enter this stage, then charge fills power. |
| ただし押し続けると一定時間ごとに充填の技を実行してしまうので | However, if you keep holding, the charge skill will execute at regular intervals |
| 最初のコントローラで「コントローラを離したら」というコマンドで技を出るようにしてます。 | The first controller uses "release controller" command to execute the skill. |
| ©パワーを充填 | Charge power |
| ©コントローラを離したりパワーがMAXなら通常技に移ります | If you release the controller or power is MAX, transition to normal move |
| ©パワーを充填 | Charge power |

---

## AyaneWP_common.cns

| Original (Japanese) | English |
|---------------------|---------|
| 跳躍ダッシュ前 | Jump dash forward |
| 跳躍ダッシュ後 | Jump dash back |
| 余計KO前 | Before extra KO |

---

## AyaneWP_cmd_AI.txt (Command File) - Mojibake Corrections

The command file was originally Shift-JIS encoded. When read as UTF-8/Latin-1, Japanese text appears as mojibake (e.g., `?z?[???h`). The following mojibake patterns have been replaced with English in the source file. Original Japanese preserved for reference:

| Mojibake (corrupted) | Original (Japanese) | English |
|----------------------|---------------------|---------|
| ?z?[???h | リバーサル | Reversal |
| ?n???g | 地面回復 | Ground recovery |
| ????g | 空中回復 | Air recovery |
| ?K?{ | 条件 | Condition |

---

## AyaneWP_cmd_AI.txt (Command File) - Full Comment Translations

| Original (Japanese) | English |
|---------------------|---------|
| AI設定 | AI settings |
| 必殺技設定 | Special move settings |
| ここには必殺技を記載してください。技名を「name =」欄に書きますが | Please write special moves here. Write the move name in the "name =" field |
| コマンドは基本的に作ったものにしてください。 | Commands should basically be what you created. |
| キャラクターは弱パッドと強パッドで技が出るように技名のコマンドで | Character can execute moves with weak and strong pad with the move name command |
| 内容が弱と強になっています。 | Content is for weak and strong. |
| 「time=20」と書くことで「コマンドを20ティック以内に入力」と定義できます。 | Writing "time=20" defines "input command within 20 ticks". |
| 下の記載には基本的に触らないでください。 | Please do not touch the descriptions below. |
| 通常技設定 | Normal move settings |
| ジャンプコマンド | Jump command |
| 上を押してから、と書く順序 | Press up, then (order of input) |
| エアジャンプコマンド | Air jump command |
| 上を押す、と書く順序 | Press up (order of input) |
| 前押し | Forward hold |
| 前を押しながら`+a、と書く順序 | Press A while holding forward |
| 後押し | Back hold |
| 後を押しながら`+a、と書く順序 | Press A while holding back |
| 押し離し指定（いじらない） | Hold release specification (do not modify) |
| パワー充填 | Power charge |
| パワーがMAXの時に充填するのは無いのでゲームにpower != 3000を返します。 | There is no charge when power is MAX, so return power != 3000 to game. |
| 詳細はpower.cnsで | Details in power.cns |
| 地面回復 | Ground recovery |
| 空中回復 | Air recovery |

---

## 使用変数メモ.txt (Variable Usage Memo)

| Original (Japanese) | English |
|---------------------|---------|
| あやねWP 使用変数 メモ | Ayane WP variable usage memo |
| fvar(8) | Reversal hold use |
| var(23) | KO display flag use |
| var(24) | KO use |
| var(25) | KO on/off flag |
| var(26) | Reversal hold flag use |
| var(27) | Reversal hold use |
| var(41) | Facing state use =0 for back, =1 for facing ctrl=1, =2 for facing ctrl=0 |
| var(42) | 5PP chain flag use |
| var(43) | 5PP strong P chain flag use |
| var(44) | 5PP strong PP chain flag use |
| var(45) | 6 strong K chain flag use |
| var(46) | Reversal chain flag use |
| var(47) | 6PP chain flag use |
| var(48) | Crouch strong K chain flag use |
| var(49) | Reversal hold state use |
| var(50) | Double jump flag |
| var(51) | AI on/off flag |
| var(53) | AI random use |

---

## あやねリードミー.txt (Ayane Readme) - Full Content

### Header
| Original (Japanese) | English |
|---------------------|---------|
| AyaneWP ver1.4 by akkin 2011.1.9 地味版 | AyaneWP ver1.4 by akkin 2011.1.9 (subtle version) |
| このキャラの二次創作などを作るのは自由です。 | You are free to create derivative works of this character. |

### Character Description
| Original (Japanese) | English |
|---------------------|---------|
| DOAのあやねです。 | This is Ayane from DOA. |
| まず、あやねらしい動きを作ることを目標にしました。 | First, the goal was to create Ayane-like movements. |
| あやねらしさはジャンプ、キックができ、あやね専用技ができ、 | Ayane-like means jump, kick are possible, Ayane-specific moves are possible, |
| 攻撃がありまして、技も多いです。 | There is attack, and there are many moves. |
| DOAであやねを使ったことのある人には、懐かしさが出ていると思いますが、 | For people who have used Ayane in DOA, I think nostalgia will come out, |
| 知らない人には、少々とっつきにくいので、是非使いに来てあやねかも知れね。 | For people who don't know, it's a bit hard to get into, so please try using Ayane. |

### Compatibility
| Original (Japanese) | English |
|---------------------|---------|
| キャラクターの動作一部に参加します。 | Participates in part of character operation. |
| 基本的に、キャラクター同士がぶつぶつでしてので、P2ステージとが合って使えないというがありました。 | Basically, characters bump into each other, so there was an issue with P2 stage compatibility. |
| 4218番と云う番が一つのキャラに使われているので、どちらかと云うと合わない用語で使われることが多い、 | Since 4218 is used for one character, it's often said to be incompatible, |
| この度、一つのキャラクターの技が不具合が出ることが判明したので修正。 | This time, it was found that one character's move had a bug, so it was fixed. |
| これをいじる条件キャラクターに使うと云う言いで。 | This is the condition for using it with other characters. |
| 元々キャラクターをぶつぶつでしたので、他のキャラでもキャラクターを充填する機会が | Originally characters bumped into each other, so the chance to charge with other characters |
| あるようになってると思います。 | I think has been made possible. |
| この言いが伝れば、他のキャラでもキャラクターを充填する機会が | If this is communicated, the chance to charge with other characters |
| あるようになってると思います。 | I think has been made possible. |
| 基本は、前:5000,0 後:5000,10 強:5000,20 の三つです。 | Basics are: Light: 5000,0 Medium: 5000,10 Strong: 5000,20 (three types). |
| これをいじる条件キャラクターに使うと云う言いで。 | This is the condition for using with other characters. |
| 普通にもキャラクターを充填したい方はこの言いで使用すればいいと思います。 | For those who want to charge normally with other characters, I think you can use it with this. |
| この言いが伝れば、他のキャラでもキャラクターを充填する機会が | If this is communicated, the chance to charge with other characters |
| あるようになってると思います。 | I think has been made possible. |
| 一読を読み出した時点で、何かも書けば、二次創作を願いしたいたいです。 | When you finish reading, if you write something, I would like to request derivative works. |

### Bug Fixes
| Original (Japanese) | English |
|---------------------|---------|
| 次は... | Next... |
| すみ不具合あじゃーが、一つのキャラの技で不具合が出ることが判明したので修正。 | Sorry, a bug was found in one character's move, so it was fixed. |
| あと、5010番あじゃーがとってもかっこよかったので修正。 | Also, 5010 bug was very cool so it was fixed. |
| 今後ともよろしくお願いします。 | Thank you for your continued support. |

### AI
| Original (Japanese) | English |
|---------------------|---------|
| キーボードで操作ができます。 | Can be operated with keyboard. |
| 2P側に選んで、ステージから進行させるとAIが表示します。 | Select 2P side, proceed from stage and AI will display. |
| ステージを開く前に2P側を一度選択すれば簡単です。 | If you select 2P side once before opening the stage, it's easy. |

### Commands
| Original (Japanese) | English |
|---------------------|---------|
| 下の表示 | Display below |
| とりあえず、必殺技ととして、コマンドは次のとおり届く。 | For now, as special moves, the commands are as follows. |
| 届くなら、あやねラッシュは3強技に繋がります。 | If it connects, Ayane Rush connects to 3 strong moves. |
| 後は、投げもいいいい繋いでいるかと思います。 | I think throws also connect well. |
| 基本技 連携技 | Basic moves, chain moves |
| 連携技 | Chain combo |
| 投げ技 | Throw |
| 6 or 4y 基本投げ | 6 or 4Y basic throw |
| 近投（掴み投げ） | Close throw (grab throw) |
| 背負い（掴み投げ） | Back throw (grab throw) |
| 63214y | 63214Y |
| キックコンボに何かができました。 | Something was added to kick combo. |
| キックに連携技がリンクで出ます。6強技使用。少々強め。 | Chain moves link from kick. 6 strong move use. Slightly strong. |
| 必殺技 | Special moves |
| 連携投げ（ハルク） | 236a or b |
| 強連携（タックル） | 214a or b |
| 軽連携（立ちタックル） | Facing 214a or b |
| 投げ技（リバーサル）上技 | 22x (opponent in air) |
| 投げ技（リバーサル）下技 | 22y (opponent on ground) |
| 超必殺技 | Super special moves |
| 連携強投げr | 236236a or b (palm + tackle) |
| あやねラッシュ(別)2強 | 236236x+y (please note, cannot in combo) |
| 下、技とあまり々々繋いでいる規定です。 | Below, the rules for connecting with moves. |
| 設定 | Settings |
| config.cns に以下の設定があります。 | The following settings are in config.cns. |
| KO表示のon/off設定 | KO display on/off setting |
| デフォルトはオフです。 | Default is off. |

### Button Layout
| Original (Japanese) | English |
|---------------------|---------|
| 下のとおり、xyab4ボタン+cz専用語2ボタンでKOF式の選択式になってます。 | As below, xyab 4 buttons + cz dedicated 2 buttons in KOF-style selection. |
| zボタン押し離しでパワー充填あり。 | Z button hold release for power charge. |
| cボタンは turn専用です。 | C button is for turn only. |

### Credits
| Original (Japanese) | English |
|---------------------|---------|
| 素材キャラクターを提供いた地元界 | Local circle that provided character materials |
| そして | And |
| UJI界 | UJI circle |
| アットホーム界 | At Home circle |
| ヴァンパイア界 | Vampire circle |
| あたますず界 | Atama Suzu circle |
| 22B界 | 22B circle |
| 関東タックル界 | Kanto Tackle circle |
| Dundeon界 | Dundeon circle |
| 異業界 | Different industry circle |
| Dru界 | Dru circle |
| その他多くの方、 | And many others, |
| このしろくろ技を提供いたゲーム界と、 | This game circle that provided the technique, |
| 全てのMUGENファンに感謝します。 | I thank all MUGEN fans. |
| そして、ああ愛し合う仲間を探している方に、ああ愛し合う仲間があります。 | And for those seeking loving companions, there are loving companions. |
| akkin | akkin |

---

## AyaneWPe.air (Animation File Comments)

| Original (Japanese) | English |
|---------------------|---------|
| キャラクター アニメーションデータ | Character animation data |
| mugenの他のdocフォルダのair.txtに詳しく書いてあります。 | Details are written in air.txt in mugen's other doc folder. |
| 立ち動作 | Stand animation |
| 立ち動作  facing | Stand animation facing |
| 振り向き動作 | Turn animation |
| しゃがみながら振り向き動作 | Crouch turn animation |
| 立ち姿勢からしゃがみ姿勢へ続行する動作 | Animation from stand to crouch |
| しゃがみ動作 | Crouch animation |
| しゃがみ姿勢から立ち姿勢へ続行する動作 | Animation from crouch to stand |
| facingしゃがみ動作 | Facing crouch animation |
| 立ち姿勢からしゃがみ姿勢へ続行する動作 | Stand to crouch transition |
| しゃがみ姿勢から立ち姿勢へ続行する動作 | Crouch to stand transition |
| 前に歩く動作 | Walk forward animation |
| 後に歩く動作 | Walk back animation |
| facing歩く動作 | Facing walk animation |
| ジャンプの開始動作 | Jump start animation |
| 通常ジャンプ動作 | Normal jump animation |
| 前ジャンプ動作 | Forward jump animation |
| 後ジャンプ動作 | Back jump animation |
| ジャンプから降りる動作 | Jump landing animation |
| 跳躍ダッシュ前 | Jump dash forward |
| 跳躍ダッシュ後 | Jump dash back |
| 前ダッシュの動作 | Forward dash animation |
| 後ダッシュ（オーバーヘッド）の動作 | Back dash (overhead) animation |
| facing前ダッシュ | Facing forward dash |
| 負けた時の動作 | Lose animation |
| 負けた時の動作 | Lose animation |
| 試合前の動作 | Pre-match animation |
| 挑発 | Taunt |
| 掴みかけ集める | Grab startup |
| 掴みかけ開始 | Grab startup |
| 立ち「軽」パッドの動作 | Stand "light" punch animation |
| 立ちfacing「軽」パッド | Stand facing "light" punch |
| 立ち 6強P | Stand 6 strong P |
| 立ち  facing 強P | Stand facing strong P |
| あれよ | Etc. |
| 4強Pの動作 | 4 strong P animation |
| 立ち「軽」キックの動作 | Stand "light" kick animation |
| 立立ち「軽」キック | Stand facing "light" kick |
| 立ち「強」キックの動作 | Stand "strong" kick animation |
| 立立ち「強」キックの動作 | Stand facing "strong" kick animation |
| しゃがみ「軽」パッドの動作 | Crouch "light" punch animation |
| facingしゃがみ「軽」パッド | Facing crouch "light" punch |
| しゃがみ「強」パッドの動作 | Crouch "strong" punch animation |
| しゃがみ「軽」キックの動作 | Crouch "light" kick animation |
| しゃがみ「軽」キックの動作 | Crouch "light" kick animation |
| しゃがみ「強」キックの動作 | Crouch "strong" kick animation |
| しゃがみ「強」キックの動作 | Crouch "strong" kick animation |
| 足払いの動作 | Sweep animation |
| 足払いを蹴って起き上がり動作 | Sweep recovery animation |
| 立ち sweep（アイ）の動作 | Stand sweep (I) animation |
| 掴み投げ構えの動作 | Grab throw stance animation |
| 掴み投げている動作 | Grab throw holding animation |
| 掴み投げられ | Grab thrown animation |
| キャラクター投げられ（相手の動作） | Character thrown (opponent animation) |
| 相手にその動きを被せるには相手に必ずある「条件ステージ」の技で指定 | To apply that animation to opponent, specify with "condition stage" move |
| してください。 | that opponent must have. |
| 条件ステージはmugenのdocフォルダの他のspr.txtとspr.gifを参照してください。 | Refer to other spr.txt and spr.gif in mugen doc folder for condition stage. |
| リバーサル動作 | Reversal animation |
| リバーサルの投げている動作 | Reversal holding animation |
| リバーサルで起き上がり動作 | Reversal recovery animation |
| ハルク | Palm (236) |
| ハルク recovery | Palm recovery |
| 大きキャラ投げかけ当たった相手の動作 | Big character throw hit opponent animation |
| 大きキャラ投げかけ当たった相手が壁に当たった動作 | Big character throw hit opponent hit wall animation |
| 軽連携（立ちタックル） 開始「軽」 | Light reversal (stand tackle) startup "light" |
| 軽連携（立ちタックル）空中「軽」 | Light reversal (stand tackle) air "light" |
| 軽連携（立ちタックル）recovery「軽」 | Light reversal (stand tackle) recovery "light" |
| 強連携（前タックル） 開始「強」 | Strong reversal (forward tackle) startup "strong" |
| 強連携（前タックル）空中「軽」 | Strong reversal (forward tackle) air "light" |
| 強連携（前タックル）recovery「軽」 | Strong reversal (forward tackle) recovery "light" |
| 掴み投げの構えの動作（跳躍） | Grab throw stance animation (jump) |
| 掴み投げている動作（近投） | Grab throw holding animation (close throw) |
| 掴み投げられ | Grab thrown |
| 掴み投げ | Grab throw |
| 掴み投げている動作 | Grab throw holding |
| 掴み投げられ | Grab thrown |
| 新上昇（軽量） | New rising (light) |
| 新上昇（軽量）の跳躍での動作「軽」 | New rising (light) jump animation "light" |
| 新上昇（軽量）のrecovery動作「軽」 | New rising (light) recovery animation "light" |
| ヒット分離 | Hit separation |
| 足払い（アイ） | Sweep (I) |
| 足払い（アイ）の終了動作 | Sweep (I) end animation |
| 足払い | Sweep |
| あやね出る | Ayane appear |
| あやね開始 | Ayane startup |
| あやねラッシュ 連携1 | Ayane Rush chain 1 |
| あやねラッシュ 連携2 | Ayane Rush chain 2 |
| あやねラッシュ 連携3 | Ayane Rush chain 3 |
| ラッシュ開始 | Rush startup |
| ラッシュ開始の終了 | Rush startup end |
| 立ちガード開始動作 | Stand guard start animation |
| しゃがみガード開始動作 | Crouch guard start animation |
| 跳躍ガード開始動作 | Jump guard start animation |
| 立ちガード動作 | Stand guard animation |
| しゃがみガード動作 | Crouch guard animation |
| 跳躍ガード動作 | Jump guard animation |
| 立ちガード終了動作 | Stand guard end animation |
| しゃがみガード終了動作 | Crouch guard end animation |
| 跳躍ガード終了動作 | Jump guard end animation |
| 立ちガードした時の震え動作 | Stand guard shake animation |
| しゃがみガードした時の震え動作 | Crouch guard shake animation |
| 跳躍ガードした時の震え動作 | Jump guard shake animation |
| 立ち姿勢と跳躍で「light」指定の上（打撃を食らった動作 | Stand and jump "light" hit animation |
| 立ち姿勢と跳躍で「medium」指定の上（打撃を食らった動作 | Stand and jump "medium" hit animation |
| 立ち姿勢と跳躍で「hard」指定の上（打撃を食らった動作 | Stand and jump "hard" hit animation |
| 立ち姿勢「light」指定の下（打撃を食らったとの繋がり動作 | Stand "light" hit slide animation |
| 立ち姿勢「medium」指定の下（打撃を食らったとの繋がり動作 | Stand "medium" hit slide animation |
| 立ち姿勢「hard」指定の下（打撃を食らったとの繋がり動作 | Stand "hard" hit slide animation |
| しゃがみに「light」指定の打撃を食らった動作 | Crouch "light" hit animation |
| しゃがみに「medium」指定の打撃を食らった動作 | Crouch "medium" hit animation |
| しゃがみに「hard」指定の打撃を食らった動作 | Crouch "hard" hit animation |
| しゃがみに「light」指定の打撃を食らったとの繋がり動作 | Crouch "light" hit slide animation |
| しゃがみに「medium」指定の打撃を食らったとの繋がり動作 | Crouch "medium" hit slide animation |
| しゃがみに「hard」指定の打撃を食らったとの繋がり動作 | Crouch "hard" hit slide animation |
| 立ち姿勢と跳躍で飛んで打撃を食らった動作（一瞬） | Stand and jump flying hit animation (instant) |
| 立ち姿勢と跳躍で飛んで打撃を食らった動作（続編？） | Stand and jump flying hit animation (continuation?) |
| 跳躍リカバー（wxyz） | Jump recovery (wxyz) |
| 弾いた動作（ground時） | Bounce animation (ground) |
| 起き上がり動作（上昇時） | Get up animation (rising) |
| 起き上がり動作（上昇時） | Get up animation (rising) |
| 弾いた動作（降下時） | Bounce animation (falling) |
| 地面に落ちてオーバーヘッドする動作 | Fall to ground overhead animation |
| 弾いたオーバーヘッド(upタイプ) | Bounce overhead (up type) |
| 弾いたオーバーヘッド(diagupタイプ) | Bounce overhead (diagup type) |
| 地面に落ちてオーバーヘッドする動作 | Fall to ground overhead animation |
| オーバーヘッド(upタイプ) | Overhead (up type) |
| オーバーヘッド(diagupタイプ) | Overhead (diagup type) |
| 弾いた動作 | Bounce animation |
| 地面に落ちてオーバーヘッドする動作(upタイプ) | Fall to ground overhead (up type) |
| 弾いたオーバーヘッドする動作(upタイプ) | Bounce overhead (up type) |
| 地面に落ちてオーバーヘッドする動作(diagupタイプ) | Fall to ground overhead (diagup type) |
| 弾いたオーバーヘッドする動作(diagupタイプ) | Bounce overhead (diagup type) |
| 弾いた続きの動作 | Bounce continuation animation |
| 弾いた続きで止まった時の動作(upタイプ) | Stopped from bounce continuation (up type) |
| 弾いた続きで止まった時の動作(diagupタイプ) | Stopped from bounce continuation (diagup type) |
| 止まっている動作 | Lying down animation |
| 続きで止まっている動作(upタイプ) | Lying down from continuation (up type) |
| 続きで止まっている動作(diagupタイプ) | Lying down from continuation (diagup type) |
| 起き上がりがある動作 | Get up animation |
| 起き上がりがある動作(upタイプ) | Get up (up type) |
| 起き上がりがある動作(diagupタイプ) | Get up (diagup type) |
| 止まって負けた動作（または5110と同じ） | Lying down lose (or same as 5110) |
| 地面から素早くリカバーをした姿勢 | Quick recovery from ground stance |
| 地面から素早くリカバーをした姿勢 | Quick recovery from ground stance |
| 続き姿勢 | Continue stance |
| すみ負け（つまりKO） | Sorry lose (i.e. KO) |
| 地味KO用 | For KO display |
| パワー充填の動き | Power charge animation |

---

## AyaneWP.cns (Common Controller Comments)

| Original (Japanese) | English |
|---------------------|---------|
| これはキャラクターのbmrファイルです。 | This is the character's bmr file. |
| リファレンスを参照してbmrを編集してください | Please edit bmr referring to the reference |
| これはKFMの変数と動作のファイルです。 | This is the KFM variable and motion file. |
| 厳密厳守、複製はしないでください。 | Strictly observe, do not duplicate. |
| 通常パワーの基本値 | Normal power base value |
| 打撃値（これ以下に設定すると強くなる） | Attack value (setting below this makes stronger) |
| 被弾値（これ以下に設定すると強くなる） | Defense value (setting below this makes stronger) |
| リバースを食らっている時に当たる被弾値 | Defense value when hit during reversal |
| 止まってから起き上がるまでのティック数 | Ticks from lying down to get up |
| 跳躍でこれだけリバースが効くか（効かせると強制リバースになるので注意） | How much reversal works in jump (note: enabling makes forced reversal) |
| hitdefで指定していない時の基本sparkグループ | Default spark group when not specified in hitdef |
| 指定していない時のガードsparkグループ | Guard spark group when not specified |
| KOした時に画面にエコーをかけるか（1でn/y） | Whether to add echo to screen on KO (1 for n/y) |
| 横並びの倍率の倍率（基本1） | Horizontal scale factor (base 1) |
| 縦並びの倍率の倍率（基本1） | Vertical scale factor (base 1) |
| キャラの幅(後方,地面) | Character width (back, ground) |
| キャラの幅(前方,地面) | Character width (front, ground) |
| キャラの幅(後方,跳躍) | Character width (back, jump) |
| キャラの幅(前方,跳躍) | Character width (front, jump) |
| キャラの高さ | Character height |
| 打撃をした時相手がガード範囲に届く最長距離 | Max distance for opponent to reach guard range when attacking |
| 打撃をした時相手がガード範囲に届く最長距離（詳しく） | Same (detailed) |
| 上で指定した倍率を詳しくにも適用するか（1でn/y） | Whether to apply above scale to projectiles (1 for n/y) |
| 頭の最上部の座標 | Head top coordinate |
| 体の中心の最上部の座標 | Body center top coordinate |
| 影の縦並びのオフセット | Shadow vertical offset |
| 使用しない | Not used |
| 前進の速度 | Forward walk speed |
| 後退の速度 | Backward walk speed |
| 前ダッシュの速度（ダッシュする時はyを-にする） | Forward dash speed (set y to - when dashing) |
| 後ダッシュの速度（ダッシュする時はyを-にする） | Back dash speed (set y to - when dashing) |
| 通常ジャンプの速度 | Normal jump speed |
| 後ジャンプの速度 | Back jump speed |
| 前ジャンプの速度 | Forward jump speed |
| 後ダッシュしながらのジャンプ速度(インプット) | Back dash jump speed (input) |
| 前ダッシュしながらのジャンプ速度(インプット) | Forward dash jump speed (input) |
| 二段ジャンプ以外の通常ジャンプの速度(インプット) | Normal jump speed except double jump (input) |
| 二段ジャンプ以外の後ジャンプの速度(インプット) | Back jump speed except double jump (input) |
| 二段ジャンプ以外の前ジャンプの速度 | Forward jump speed except double jump |
| 跳躍でジャンプする回数 | Number of jumps in air |
| 跳躍でジャンプする最高の高さ | Max height for air jump |
| 重力 | Gravity |
| 立ち姿勢の摩擦係数 | Stand friction coefficient |
| しゃがみ姿勢の摩擦係数 | Crouch friction coefficient |
| ステージの解説 | Stage explanation |
| type = ? S/C/A/L r:立ち/b:しゃがみ/`:跳躍/k:ライ | type = ? S/C/A/L S:stand C:crouch A:air L:lying |
| movetype = ? I/A/H h:通常動作/`:打撃動作/g:ダッシュを食らっている動作 | movetype = ? I/A/H I:normal A:attack H:getting hit by dash |
| physics = ? S/C/A/N r:立ち/b:しゃがみ/`:跳躍/m:無視 | physics = ? S/C/A/N S:stand C:crouch A:air N:ignore |
| juggle = ? その打撃に使うジャグル数 | juggle = ? juggle count for that attack |
| タイムオーバーで負けた時 | When lost by time over |
| 負試合開始 | Lose match start |
| 負けた動作2 | Lose animation 2 |
| 負けた動作3 | Lose animation 3 |
| 開始前の開始 | Pre-start |
| 開始前の動作 | Pre-start animation |
| 開始前の動作 vs他 | Pre-start animation vs other |
| 挑発の動作 | Taunt animation |
| facing続行 | Facing continuation |
| facingStand | Facing stand |
| facingから前続行 | Facing to forward continuation |
| facingしゃがみ | Facing crouch |
| facingStand to Crouch | Facing stand to crouch |
| facingCrouch to Stand | Facing crouch to stand |
| facing歩く | Facing walk |
| facing前ダッシュ | Facing forward dash |
| 立ち軽Pの動作 | Stand light P animation |
| 立ち軽PPの動作 | Stand light PP animation |
| 立ちfacing軽Pの動作 | Stand facing light P animation |
| 立ちfacingPPの動作 | Stand facing PP animation |
| 立ち6強Pの動作 | Stand 6 strong P animation |
| 立ちfacing 強Pの動作 | Stand facing strong P animation |
| 立ち「軽」キックの動作 | Stand "light" kick animation |
| 立立ち「軽」キック | Stand facing "light" kick |
| 立ち「強」キックの動作 | Stand "strong" kick animation |
| 立立ち「強」キックの動作 | Stand facing "strong" kick animation |
| しゃがみ「軽」パッドの動作 | Crouch "light" punch animation |
| facingしゃがみ「軽」パッド | Facing crouch "light" punch |
| しゃがみ「強」パッドの動作 | Crouch "strong" punch animation |
| しゃがみ「軽」キックの動作 | Crouch "light" kick animation |
| しゃがみ「軽」キックの動作 | Crouch "light" kick animation |
| しゃがみ「強」キックの動作 | Crouch "strong" kick animation |
| しゃがみ「強」キックの動作 | Crouch "strong" kick animation |
| 足払いの動作 | Sweep animation |
| 足払いを蹴って起き上がり動作 | Sweep recovery animation |
| 立ち sweep（アイ）の動作 | Stand sweep (I) animation |
| 跳躍「軽」パッドの動作 | Jump "light" punch animation |
| 跳躍「強」パッドの動作 | Jump "strong" punch animation |
| 跳躍「軽」キックの動作 | Jump "light" kick animation |
| 跳躍「強」キックの動作 | Jump "strong" kick animation |
| 掴み投げ構えの動作 | Grab throw stance animation |
| 掴み投げている動作 | Grab throw holding animation |
| 掴み投げられ | Grab thrown |
| リバーサル動作 | Reversal animation |
| リバーサルの投げている動作 | Reversal holding animation |
| リバーサルで起き上がり動作 | Reversal recovery animation |
| ハルク | Palm |
| ハルク recovery | Palm recovery |
| 掴み投げ | Grab throw |
| 掴み投げている動作 | Grab throw holding |
| 新上昇（軽量） | New rising (light) |
| 新上昇（軽量） | New rising (light) |
| 連携投げ（前） | Chain throw (forward) |
| 連携投げ（前） | Chain throw (forward) |
| あやねラッシュ 連携1 | Ayane Rush chain 1 |
| あやねラッシュ 連携2 | Ayane Rush chain 2 |
| あやねラッシュ 連携3 | Ayane Rush chain 3 |
| 掴み投げ | Grab throw |
| 掴み投げ | Grab throw |
| 足払い（アイ） | Sweep (I) |
| 足払い（アイ） | Sweep (I) |
| 新上昇（軽量） | New rising (light) |
| 新上昇（軽量） | New rising (light) |
| AI専用コントローラ | AI专用 controller |
| facing用パッド | Facing pad |
