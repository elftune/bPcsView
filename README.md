# Notice

- This is a personal project. I am not accepting issues or pull requests at this time.
- これは個人開発プロジェクトのため、Issueやプルリクエストは受け付けていません。

# Notice2 (2026/12/30追記)

- 本ソフトウェアを使用したことによる一切の損害等について責任を負いませんのでご了承ください。
- RANDOM譜面の展開結果をデスクトップに保存できますが、BGA/WAV等を絶対パス付きで保存したファイルを他人に渡した場合、個人情報の流出につながる恐れがありますのでご注意ください（Cドライブでユーザー名がわかってしまうなど。なお、絶対パス付きのファイルを人にあげても、まず動かないので意味はありません）。また、相対パスで保存する場合も、BMSファイルの前半部分に元のBMSのフルパスが入ります。コメント行なのでもし誰かにあげたりする場合は、不要な情報は削除してください）
- 配布ZIPの中のREADME.mdが古い場合、このページの内容が優先されます。

# bPcsView

- BMSビューワーです(見る/聞くだけ)。過去作 `bP` のスピンオフです。
- ウィンドウを小さくして画面端に置いてプレイリストで連続再生、なんてことができます（というかそういう目的のアプリです）
- Ch.01(バックコーラスチャンネル)やCh.02～09(制御用チャンネル)など普段目にしないチャンネルを見られます。Ch.01にはラストに面白いノートが置いてあるBMSがあったりするのでいろいろ見てみましょう！


![bPcsView](png/clip_1.png)
BMS: Lyrith -迷宮リリス-[INSANE] | ユメミド, Movie:テンソル / Illust:遥壱朗 / Arrange:LeaF

- 再生開始の通知 (右下)
- BMS一覧の表示ウィンドウ (背面)
- Ch.01のレーンごとのミュート設定ウィンドウ (左下)

## 使い方

- ダウンロードは [Releases](https://github.com/elftune/bPcsView/releases/) から行えます。ZIPファイルをダウンロードして任意のフォルダに展開してください。なおソースファイルの配布は行っておりません
- `bPcsView.exe` を実行してください。ダウンロード数が少ないのでWindowsの保護機能により実行がブロックされると思いますが、詳細表示から実行を選んでください
- BMSファイルのドラッグ&ドロップ、BMS一覧やプレイリストからファイルをダブルクリック、コマンドラインから `bPcsView BMSファイル名` 等で再生します
- 実行ファイルと同じフォルダに `ffmpeg` フォルダを作り、ffmpeg公式サイトから入手したファイル一式を置くと、動画再生ルーチンを ffmpeg に任せることもできます（DxLib標準より若干軽いと思う）

## 仕様

- 再生するBMSに `#BANNER` 指定があれば通知で表示します(デフォルトはOFF)
- マウスホイールころころで表示するChを変更します
- チャンネル群ごとにミュートをかけることができます。Ch.01はレーンごとにミュートかけることができます
- Ch.01のレーンごとにミュートをかける場合は `Ch01` の右の `...` をクリックしてください
- 曲情報データベースとして```mydatabase.db``` が.exeと同じフォルダに作成されます
- メイン画面で F11 を押すと最大化し、もう一度押すと元の大きさに戻ります。
- CodePage (文字コード) は適当に自動判定します（Shift_JIS、韓国語、UTF-8、UTF-16くらいしか判定しません。判定できなかったのはBOMなしUTF-8として読み込みます）
- 右下の設定パネルの白い部分を長押しするとパネルが隠れ、右下に［復帰］が出ます。［復帰］をクリックすると元に戻ります。ウィンドウを小さくして 60fps になる大きさ（縦か横が初期サイズの半分以下）にしたときも、パネルが隠れます
- 画面（右下のパネル以外）をダブルクリックすると、メニューの「画面サイズ初期化」と同じく、ウィンドウを初期サイズに戻します。初期状態でもう一度ダブルクリックすると、直前の大きさと位置（最大化していたときは最大化）に戻ります
- 画面が5秒以上固まると、.exeと同じフォルダの ```Log2.txt``` に記録し、調査用のダンプファイル ```Freeze_日時.dmp``` を保存します（1回の起動で1回だけ）。数百MB～数GBになることがあるので、不要なら削除してください。メモリの内容がそのまま入っているので、人に渡すときは注意してください

## ffmpeg について（任意・各自で入手してください）
- ffmpeg は**このリポジトリ・配布物には含めていません**。ffmpeg のバイナリは GPL / LGPL で配布されているため、使う場合は各自で入手してください。
- 入手先の例（Windows 用ビルド）
  - https://www.gyan.dev/ffmpeg/builds/
  - https://github.com/BtbN/FFmpeg-Builds/releases （「shared」版）
- 置き場所：実行ファイル（bPcsView.exe）と同じフォルダに ```ffmpeg``` フォルダを作り、ffmpeg 一式（```ffmpeg.exe```、```ffprobe.exe``` と .dll）を入れてください。
  - ビルドする場合は、プロジェクトのフォルダに ```ffmpeg``` フォルダを置いておくと、ビルド時に出力先へコピーされます。
- 設定メニュー「動画BGAをffmpegで別スレッドデコードする」が ON（既定）のとき、動画BGAを ffmpeg で別スレッドでデコードします。描画が重くなりにくくなります。
- ffmpeg が無い・開けない動画は、これまでどおり ＤＸライブラリ（Windows の Media Foundation）で再生します。
- bPcsView は ffmpeg.exe を別のプロセスとして起動して使うだけで、ffmpeg をプログラムに組み込んではいません。 


# ライセンス・著作権表示
# サードパーティ ライセンス・著作権表示 / Third-Party Notices

bPcsView は以下のソフトウェアを使用しています。各ソフトウェアの著作権は、それぞれの著作権者に帰属します。

bPcsView uses the following third-party software. Each is the property of its respective copyright holders.

---

## ＤＸライブラリ (DX Library)

- https://dxlib.xsrv.jp/
- 同梱ファイル：`DxLibW_x64.dll`

```
DX Library Copyright (C) 2001-2019 Takumi Yamada.
```

ＤＸライブラリが内部で使用している以下のライブラリについて、ＤＸライブラリの利用規約（`DxLib.txt`）に従い、使用している機能に応じた著作権表示を記載します。

### JPEG 画像の読み込み（libjpeg）

```
libjpeg Copyright (C) 1991-2013, Thomas G. Lane, Guido Vollbeding.
```

This software is based in part on the work of the Independent JPEG Group.

### PNG 画像の読み込み（libpng / zlib）

```
libpng Copyright (C) 2004, 2006-2012 Glenn Randers-Pehrson.
zlib Copyright (C) 1995-2012 Jean-loup Gailly and Mark Adler.
```

### Ogg Vorbis 音声・Ogg Theora 動画の読み込み

```
Copyright (C) 2002-2009 Xiph.org Foundation

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:

- Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.

- Redistributions in binary form must reproduce the above copyright
notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.

- Neither the name of the Xiph.org Foundation nor the names of its
contributors may be used to endorse or promote products derived from
this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
``AS IS'' AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE FOUNDATION
OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

### 乱数（GetRand：Mersenne Twister）

```
Mersenne Twister
Copyright (C) 1997 - 2002, Makoto Matsumoto and Takuji Nishimura,
All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions
are met:

1. Redistributions of source code must retain the above copyright
notice, this list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright
notice, this list of conditions and the following disclaimer in the
documentation and/or other materials provided with the distribution.

3. The name of the author may not be used to endorse or promote products
derived from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE AUTHOR ``AS IS'' AND ANY EXPRESS OR
IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES
OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.
IN NO EVENT SHALL THE AUTHOR BE LIABLE FOR ANY DIRECT, INDIRECT,
INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT
NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
(INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF
THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
```

---

## Microsoft.Data.Sqlite

- https://github.com/dotnet/efcore
- 同梱ファイル：`Microsoft.Data.Sqlite.dll`
- License: MIT

```
The MIT License (MIT)

Copyright (c) .NET Foundation and Contributors
© Microsoft Corporation. All rights reserved.

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## SQLitePCLRaw

- https://github.com/ericsink/SQLitePCL.raw
- 同梱ファイル：`SQLitePCLRaw.batteries_v2.dll`、`SQLitePCLRaw.core.dll`、`SQLitePCLRaw.provider.e_sqlite3.dll`、`runtimes\...\e_sqlite3.dll`
- License: Apache License, Version 2.0（全文：https://www.apache.org/licenses/LICENSE-2.0 ）

```
Copyright 2014-2024 SourceGear, LLC

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```

---

## SQLite

- https://www.sqlite.org/
- `e_sqlite3.dll` に含まれています。SQLite はパブリックドメインです（https://www.sqlite.org/copyright.html ）。

---

## ffmpeg（同梱していません）

- ffmpeg は bPcsView の配布物には**含まれていません**。使う場合は、利用者が各自で入手して `ffmpeg` フォルダに置きます（README.md を参照）。
- ffmpeg のバイナリは、ビルドによって GPL または LGPL で配布されています。入手したビルドに付属するライセンスに従ってください。
- bPcsView は ffmpeg.exe を別のプロセスとして起動して使うだけで、ffmpeg のライブラリをリンクしていません。
