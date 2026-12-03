---
title: "【Mac2台持ち必見】Magic Keyboard/Trackpadの接続先をシームレスに切替える「Magic Switch」導入ガイド"
emoji: "⌨️"
type: "tech" # tech: 技術記事 / idea: アイデア
topics: ["Mac", "macOS", "Bluetooth", "OSS", "ガジェット"]
published: false
---

## はじめに

突然ですが、皆さんは**Macを2台持ち**していますか？

私はMacを2台、1台のモニターにつないで使っています。  
モニターの入力切り替えボタンを押せば画面はすぐ切り替わるのですが、、、

**Magic KeyboardとMagic Trackpadはついてこない😇**

毎回「システム設定 → Bluetooth」を開いて接続を解除して、もう片方のMacでつなぎ直して…という作業にうんざりしていました。
USB切り替え器（KVMスイッチ）を買えば解決しますが、せっかくのワイヤレス環境なのにケーブルは増やしたくない。

そんな時に見つけたのが **Blue Switch** というOSSです。
…が、調べてみると**2年前から更新が止まっている**、、、

本記事では、そこから後継の **Magic Switch** にたどり着き、**ワンクリックでキーボードとトラックパッドの接続先を切り替えられる**環境を作るまでの流れと、設定できる便利機能をまとめます。  
調べた限り日本語の情報があまりなかったので、同じ悩みを持つ方の参考になれば幸いです🙌

:::message
**この記事でわかること**
- Blue Switch と後継の Magic Switch の違い
- Magic Switch の初期設定と、Macが見つからない時の対処法
- **Settings で設定できる便利機能**
:::

## Blue Switch は2年前から更新されていない…

**Blue Switch** は、Magic Keyboard / Trackpad / Mouse をメニューバーのワンクリックでMac間で切り替えられるアプリです。

https://github.com/HoshimuraYuto/blue-switch

コンセプトは最高なのですが、2026年12月時点で調べてみると、

- 最後のリリースは **v1.0.0（2024年12月）** で、そこからコミットなし
- **macOS Tahoe（26）でビルドが通らない**修正PRが出ているが、マージされず放置

という状態でした。

:::message alert
さらに、Mac同士の通信が**認証も暗号化もされていない**ため、**同じWi-Fiにいる第三者がキーボードを奪える**状態です。カフェや会社のWi-Fiで使う方は特に注意が必要です。
:::

**結論：Blue Switch を今から使うのはおすすめしません🙅‍♂️**

## 後継の「Magic Switch」を見つけた！

Blue Switch の Issue を漁っていたところ、「こっちで直したよ」というコメントとともに紹介されていたのが **Magic Switch** です。

https://github.com/MegaManSec/magic-switch

Blue Switch をフォークして、セキュリティを強化したアプリです。

:::message
**✨ Magic Switch のここがすごい**

- 🔐 **通信は暗号化＋相互認証**
  Mac同士をペアリングコードで紐づけるので、同じWi-Fiの第三者に奪われない
- 🚀 **開発が超活発**
  ほぼ毎日リリースされていて、Starの数も本家超え（2026/12/3 時点）
- 🛠️ **便利機能がモリモリ**
  ショートカットキーやモニター連動など（後述）
:::

### 仕組みをざっくり

Magic系の機器は「**最後に使ったMac**」にしか再接続しません。
Magic Switch は切り替えのたびに**ペアリングを解除 → 相手のMacで再ペアリング**を自動でやってくれます。

## インストール

:::message alert
**全部の機能を使いたいなら App Store版ではなく GitHub版 / Homebrew版を入れてください（2026/12/3 時点）**
「モニターの入力切替と連動」の機能（後述の便利機能⑥）は App Store版では使えません。私は App Store版を入れたあとに気づいて、入れ替えるハメになりました、、、
:::

```zsh
# Homebrew で入れる場合
brew install --cask megamansec/tap/magic-switch
```

もしくは [GitHub Releases](https://github.com/MegaManSec/magic-switch/releases/latest) から `app.zip` をダウンロードして、`Magic Switch.app` を「アプリケーション」フォルダに移動します。
GitHub版も**Appleの公証済み**なので、起動時に警告で止められることはありません。アップデートもアプリが自動でやってくれます。

インストールしたら、**両方のMac** で Magic Switch を起動し、以下を許可しておきます。

- **Bluetooth**
- **ローカルネットワーク**
- **通知**（オフだと、切り替えに失敗しても何も表示されません）

## 初期設定

### 1. 機器はどちらか1台のMacとだけペアリング

いつも通り「システム設定 → Bluetooth」で、Magic Keyboard / Trackpad を**片方のMacだけに**つなぎます。
もう片方のMacで手動でペアリングする必要はありません（最初の切り替え時に Magic Switch がやってくれます）。

### 2. Mac同士をペアリングコードで紐づける（両方のMacで）

メニューバーのアイコン → **Settings → Pairing** を開きます。

- 片方のMacで **Generate Code** → コードが表示される
- もう片方のMacで **Enter Code** → 同じコードを入力

両方に**同じ8文字の fingerprint** が表示されたら成功です🎉

### 3. 相手のMacを選ぶ（両方のMacで）

**Macs** タブの「Macs Found on the Network」から相手のMacを選びます。

### 4. 切り替えたい機器を登録

手順1で機器をつないだMacで **Peripherals** タブを開き、切り替えたい機器の **＋** を押します。

:::message alert
**登録した機器は「まとめて」切り替わります！**
私は何も考えずに AirPods やBluetoothのギターアンプまで登録していて、危うく切り替えるたびにそれらまで向こうのMacに持っていかれるところでした😇
**キーボード・トラックパッド・マウスだけ**登録しておくのがおすすめです。（AirPods は Apple 純正の自動切り替えがあるので不要かと）  
:::

### 5. 相手のMacに同期

**Macs** タブで、相手のMacの横にある **Sync**（ぐるぐる矢印）を押せば準備完了です！

## ふだんの使い方

| 操作 | 何が起きるか |
|---|---|
| メニュー → **相手のMacの名前** | 登録した機器をまとめて移動（手元にあれば送る、相手にあれば取ってくる） |
| メニュー → **機器の名前** | その機器だけ移動 |

## 便利機能（Settings → Other）

ここからは、**Settings → Other** で設定できる便利機能を紹介します。

### 便利機能①：ログイン時に自動で起動（Open at Login）

Macを起動したら Magic Switch も自動で立ち上がります。**両方のMacでオンにしておく**のがおすすめです（macOS 13 以降）。

### 便利機能②：ショートカットキーで切り替え（Keyboard Shortcuts）

どの画面からでも、キー操作だけで機器を「送る（send）」「取る（take）」「切り替える（toggle）」ができます。

「送る」と「取る」を別々のキーに登録するのがおすすめです。同じキーを2回押しても行ったり来たりしないので迷いません。
「取る」は、**相手のMacがスリープ中でも**使えます。

### 便利機能③：スリープ時に機器を相手に渡す（Release peripherals when this Mac sleeps）

**初期設定: オン**

Macをスリープしたりノートを閉じたりすると、機器を相手のMacに渡してくれます。
スリープ中のMacを機器が待ち続けて固まる、という事故を防げるので、**オンのまま**にしておきましょう。

### 便利機能④：機器が切れたら自動で再接続（Reconnect peripherals if they drop）

**初期設定: オン**

機器の接続が切れたときや、スリープから復帰したときに、**最大10分間**つなぎ直しを試み続けてくれます。
固まった機器も、電源を入れ直すだけで数秒で戻ってきます。

### 便利機能⑤：ディスプレイにつないだら機器を取ってくる（Take Peripherals When a Display Connects）

MacBook をデスクのモニターにつないだ瞬間に、キーボードとトラックパッドを手元に持ってきてくれます。
「家に帰ってきて MacBook をモニターにつなぐ」という使い方の人にぴったりです。

### 便利機能⑥：モニターの入力切替と連動（Take Peripherals When a Monitor Switches Input）

**1台のモニターに2台のMacをつないで、入力ボタンで切り替えている**人向けの機能です。
モニターの入力を切り替えるだけで、キーボードとトラックパッドもついてきます✨

:::message alert
**使える条件**
- **GitHub版 / Homebrew版**の Magic Switch（App Store版では使えません）
- **Apple シリコン（M1以降）のMac**
- **DDC/CI に対応したモニター**（モニターの入力状態をMacから読み取るための規格です）
:::

設定方法は以下の3ステップです。

1. **Use a monitor cabled to both Macs** をオンにする
2. モニターが**このMacの画面を映しているとき**に、モニターの行をオンにする
   → モニターをこのMacの入力に戻すと、機器を取ってくる
3. **Send peripherals when a monitor switches to your other Mac** で、相手のMacがつながっている入力を選ぶ
   → モニターを相手のMacに切り替えると、機器を送る

モニターの行に「**DDC/CI input unavailable**」と出る場合は、モニター本体のメニューから DDC/CI をオンにしてみてください。

<!-- TODO: 実際にモニターを切り替えたときの感想・GIF を入れる -->

### 便利機能⑦：Bluetooth経由でMac同士をつなぐ（Connect over Bluetooth when the network can't）

会社のWi-FiやVPNなどで、Mac同士がネットワーク越しにやり取りできない場合に、**Bluetoothで代わりにやり取り**してくれます（もちろん暗号化されています）。
両方のMacでオンにする必要があります。

### 便利機能⑧：ペアリングを解除せずに切り替え（Switch peripherals without unpairing them）

**初期設定: オフ**

2台のMacに同時にペアリングしておける機器（一部のヘッドホンなど）向けの設定です。
**Magic Keyboard / Trackpad / Mouse を使うならオフのまま**にしてください。オンにすると、最後に使ったMacに戻ってしまいます。

### 便利機能⑨：自動アップデート（Updates）

GitHub版 / Homebrew版は、1日1回新しいバージョンを確認して**自動で更新**してくれます（App Store版は App Store が更新します）。
リリースノートを読んでから更新したい人は、**Download and install updates automatically** をオフにしておきましょう。

## Macが見つからない時は

「Macs Found on the Network」に相手のMacが出てこない場合は、上から順に試してみてください。

### 1. IPアドレスで直接追加する（一番早い）

エラーメッセージに表示されている IPアドレスとポートを、**相手のMac**で入力します。

- 相手のMacの Magic Switch → **Macs** タブ → **＋**
- アドレス（例: `192.168.0.6`）とポート `41952` を入力

**どちらか片方から追加すれば、両方向でつながります。**
会社のMacなど、管理されている端末だとBonjour（ネットワーク上で自分の存在を知らせる仕組み）が止められていることがあるので、この方法が確実です。

### 2. ローカルネットワークの許可を入れ直す（両方のMacで）

「システム設定 → プライバシーとセキュリティ → **ローカルネットワーク**」で Magic Switch を一度オフ → オンにして、アプリを再起動します。
オンになっているように見えても、入れ直すと直ることがあります。

### 3. Bluetooth経由でつなぐ

便利機能⑦の **Connect over Bluetooth when the network can't** を両方のMacでオンにします。

:::details ちょっとマニアックな確認方法（ターミナル）
Mac同士がつながっているかは、ターミナルからも確認できます。

```zsh
# Magic Switch の Bonjour 通知がネットワークに流れているか（Ctrl+C で終了）
dns-sd -B _magicswitch._tcp local.

# 相手のMacの Magic Switch に届くか（succeeded と出ればOK）
nc -z -v 192.168.0.3 41952
```
:::

## 機器がつながらない時は

**機器の電源を一度オフ → オンにしてください。** だいたいこれで直ります。
Magic系の機器は最後に使ったMacを待ち続けるため、電源を入れ直すと Magic Switch が数秒でつなぎ直してくれます。

それでもダメなら、**充電ケーブルでMacにつなぐ**と、そのMacと強制的にペアリングされます。

## まとめ

2年前から更新が止まっていた Blue Switch から、後継の Magic Switch に乗り換えて、

**ワンクリック（やショートカット、モニター切替）で、キーボードとトラックパッドの接続先が切り替わる**

という理想の環境ができました！KVMスイッチもケーブルもいりません🎉

「OSSの更新が止まっている…」と諦める前に、**フォークやIssueを覗いてみる**と、誰かが引き継いでくれていることもあります。今回はまさにそのパターンでした。
作者さんに感謝しつつ、気に入った方は ⭐Star や [GitHub Sponsors](https://github.com/sponsors/MegaManSec) で応援してみてください☺️

## 参考リンク

**Magic Switch**
- [Magic Switch（GitHub）](https://github.com/MegaManSec/magic-switch)
- [Magic Switch（Mac App Store）](https://apps.apple.com/us/app/magic-switch/id6816653452)
- [Homebrew tap](https://github.com/MegaManSec/homebrew-tap)

**Blue Switch（本家）**
- [Blue Switch（GitHub）](https://github.com/HoshimuraYuto/blue-switch)
- [PR #2 - fix: macOS Tahoe compatibility](https://github.com/HoshimuraYuto/blue-switch/pull/2)
