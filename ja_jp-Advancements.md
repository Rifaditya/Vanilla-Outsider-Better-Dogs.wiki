# 進捗と実績ガイド

*[[ホーム|ja_jp-Home]] / 進捗*

---

## 🏆 農業タブの進捗ツリー構造

**Vanilla Outsider: Better Dogs** は、Minecraft の「農業 (Husbandry)」タブ内に直接13個の専用進捗を追加します：

```
[農業ルート進捗]
  └── On Guard!
        ├── A Pack of Guardians
        └── On Patrol
  └── A Pack of Personalities
  └── Keep it in the family
        ├── Fresh Blood
        └── A Fresh Start
  └── Double Trouble
        ├── Triple Threat
        │     └── Puppy Rain
        └── Litter Legend
  └── Looking for a Home
  └── Self-Service
```

---

## 📜 進捗リファレンス一覧表

| 進捗名 | フレーム | アイコン | 達成条件・トリガー基準 | 親進捗 |
| :--- | :---: | :---: | :--- | :--- |
| **警戒せよ！ (On Guard!)** | 通常 (Task) | `minecraft:bone` | スニーク＋骨で懐いたオオカミを初めてガードモードにする。 | 農業ルート |
| **番犬の群れ (A Pack of Guardians)** | 目標 (Goal) | `minecraft:iron_sword` | **すべての個性**（普通、攻撃的、平和主義）のオオカミを各1匹以上ガードモードにする。 | 警戒せよ！ |
| **パトロール中 (On Patrol)** | 目標 (Goal) | `minecraft:shield` | ガード中の攻撃型オオカミに、12ブロック巡回圏内の敵対モブを討伐させる。 | 警戒せよ！ |
| **個性豊かな群れ (A Pack of Personalities)** | 目標 (Goal) | `minecraft:wolf_spawn_egg` | **全種類の個性**（普通、攻撃的、平和主義）のオオカミを各1匹以上懐かせる。 | 農業ルート |
| **近親交配 (Keep it in the family)** | 通常 (Task) | `minecraft:rotten_flesh` | 血縁の近いオオカミ同士を交配させ、未熟児（インブリード・ラント）を産ませる。 | 農業ルート |
| **新たな血筋 (Fresh Blood)** | 目標 (Goal) | `minecraft:bone` | 未熟児を血縁のないオオカミと交配させて健康な子犬を産ませ、血統を回復する。 | 近親交配 |
| **新たな旅立ち (A Fresh Start)** | 挑戦 (Challenge) | `minecraft:golden_apple` | 未熟児に金のリンゴを与えてペナルティを完治させる。報酬: 100 XP。 | 近親交配 |
| **ダブル・トラブル (Double Trouble)** | 通常 (Task) | `minecraft:wolf_spawn_egg` | 懐いたオオカミを繁殖させ、1回の出産で **2匹の子犬** を産ませる。 | 農業ルート |
| **トリプル・スレット (Triple Threat)** | 目標 (Goal) | `minecraft:wolf_spawn_egg` | 懐いたオオカミを繁殖させ、1回の出産で **3匹の子犬** を産ませる。 | ダブル・トラブル |
| **子犬の雨 (Puppy Rain)** | 挑戦 (Challenge) | `minecraft:wolf_spawn_egg` | 懐いたオオカミを繁殖させ、最大産仔数である **4匹の子犬** を産ませる。報酬: 100 XP。 | トリプル・スレット |
| **子宝の伝説 (Litter Legend)** | 挑戦 (Challenge) | `minecraft:experience_bottle` | すべての産仔数（2匹、3匹、4匹）の出産を各1回以上経験する。報酬: 250 XP。 | ダブル・トラブル |
| **新しい家族を求めて (Looking for a Home)** | 通常 (Task) | `minecraft:paper` | スニーク＋紙で懐いた犬を右クリックし、里親募集（譲渡待機）状態にする。 | 農業ルート |
| **セルフサービス (Self-Service)** | 通常 (Task) | `minecraft:cooked_beef` | 負傷した懐いた犬に、地面に落ちている肉を食べさせて自己回復させる。 | 農業ルート |

---

## 🛠️ 技術トリガー一覧

データパック作成者は以下のカスタムクライテリアを参照可能です：

* `betterdogs:tame_wolf_personality` — オオカミを懐かせた時に判定。
* `betterdogs:guard_wolf_personality` — ガードモードに入った時に判定。
* `betterdogs:inbred_wolf` — 未熟児が生まれた時に判定。
* `betterdogs:outcross_runt` — 未熟児の異系交配成功時に判定。
* `betterdogs:cure_inbred` — 金のリンゴで完治させた時に判定。
* `betterdogs:wolf_litter` — 子犬誕生時に産仔数を判定。
* `betterdogs:put_up_for_adoption` — 紙で譲渡待機にした時に判定。
* `betterdogs:on_patrol` — ガード中のオオカミが敵を倒した時に判定。
* `betterdogs:self_service` — 地面の餌を食べて回復した時に判定。

---

*へ戻る [[ホーム|ja_jp-Home]]*
