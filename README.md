# pim_term

オンライン（Discord）とオフライン（会場）を同時繋ぐハイブリッド形式のLightning Talk 会における、映像・音声システムの構想。

---

## 1. システム全体構成

映像（ミントグリーン）と音声（オレンジ）のルーティング構成は以下の通りです。
なお、Projecterとしているのは会場にあるAVラックを指しています。

```mermaid
flowchart TD
    Presenter --> Discord
    Mic --> Projecter
    Mic --> Discord
    Discord --> Projecter
    Projecter --> offlineAudience
    Projecter --> offlineAudience
    offlineAudience --> Discord
    offlineAudience --> Discord
    onlineAudience --> Discord
    onlineAudience --> Discord
    Presenter --> Mic
    Discord --> onlineAudience
    Discord --> onlineAudience
    Discord --> Projecter

    linkStyle 0 stroke:#7BCCAC,stroke-width:4px
    linkStyle 3 stroke:#7BCCAC,stroke-width:4px
    linkStyle 4 stroke:#7BCCAC,stroke-width:4px
    linkStyle 6 stroke:#7BCCAC,stroke-width:4px
    linkStyle 8 stroke:#7BCCAC,stroke-width:4px
    linkStyle 11 stroke:#7BCCAC,stroke-width:4px
   
    linkStyle 1 stroke:#ffa23e,stroke-width:4px
    linkStyle 2 stroke:#ffa23e,stroke-width:4px
    linkStyle 5 stroke:#ffa23e,stroke-width:4px
    linkStyle 7 stroke:#ffa23e,stroke-width:4px
    linkStyle 9 stroke:#ffa23e,stroke-width:4px
    linkStyle 10 stroke:#ffa23e,stroke-width:4px
    linkStyle 12 stroke:#ffa23e,stroke-width:4px
    linkStyle 13 stroke:#ffa23e,stroke-width:4px 

```

### 概要
* 発表者スライド等: 発表者はDiscordにて画面共有を行い、Discord画面をプロジェクターへ出力
* 音声（発表者）: 会場マイクから、会場スピーカーとDiscordへ配信します。
* 音声（オンライン参加者）: Discordの音声を会場スピーカーへ出力します。

## 検討事項
会場マイクからの入力をDiscordと会場スピーカーの二手に分岐する方法が3つあります。
1. 会場マイクをAVラックに接続し、その出力をDiscordに接続しているPCにマイクとして入力、もう一方で会場スピーカーにも出力
2. 会場マイクをDiscordに接続しているPCにマイクとして(オーディオインターフェイスなどを使用して)入力、`このデバイスを聞く`機能でDiscordからの音声と一緒にAVラックに入力し、会場スピーカーから出力
3. 発表者のPCのマイクに喋ってもらい、その音声をDiscord音声として会場スピーカーから出力(遅延が酷そう)

## ハウリングの防止について
前項の設定に依ってハウリングの防止策は変わりますが、基本的にどのソースをどこに分岐し、どこに混ぜているかを意識して運用するべきです。
