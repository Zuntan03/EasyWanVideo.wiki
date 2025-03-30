**調査＆執筆中です！**

[Wan Fun Control](https://huggingface.co/alibaba-pai/Wan2.1-Fun-1.3B-Control) で動画と画像から動画を生成する VI2V のチュートリアルです。

画像からの動画生成の I2V や、プロンプトからの動画生成の T2V と比べて、VI2V には次の利点があります。

- 圧倒的に計算コストが低く、より高速に生成できます。
	- 他の手法では同等の計算量では動画の品質が低くなりますが、VI2V は元の動画がある分動きの品質が担保されやすくなり、1.3B モデルでも一定の品質を得られます。
	- 動画生成としては生成時間がとても短いので、ガチャがはかどります。
- I2V と同様にキャラやシチュエーションを強力に制御しつつ、LoRA がないと制御が難しかった動きを再現できます。
- 元の動画の音声を、生成する動画で活用することができます。

VI2V の欠点は **元動画が必要** なことと、準備に手間が掛かることです。  
また、大きな動きに合わせて書き換える際に、写実調に寄せられる課題があります（そのうち LoRA で解決？）。  

**NSFW などの動画を元の動きや音声を活用しつつ、お好みのキャラやシチュに変更できます。**

VI2V は動きが元動画に準ずるため、素材の準備に手間がかかります。  
EasyWanVideo では追加の動画編集ソフトなどを覚えなくとも VI2V ができる環境を用紙してありますので、チュートリアル形式で手順を説明します。

- [1. 元動画の用意](#1-元動画の用意)
	- [動画の注意事項](#動画の注意事項)
	- [自分で撮影](#自分で撮影)
	- [インターネットからダウンロード](#インターネットからダウンロード)
	- [PC 画面をスクリーンキャプチャ](#pc-画面をスクリーンキャプチャ)
	- [I2V や T2V の動画生成](#i2v-や-t2v-の動画生成)
- [2. 元動画の用意](#2-元動画の用意)
	- [元動画の再生速度を変更](#元動画の再生速度を変更)
	- [元動画を切り出す](#元動画を切り出す)
	- [元動画の前処理](#元動画の前処理)
- [3. 元画像の用意](#3-元画像の用意)
- [4. VI2V 動画生成](#4-vi2v-動画生成)
- [5. 音声の用意](#5-音声の用意)
	- [音声の生成](#音声の生成)
	- [音声をコラージュ](#音声をコラージュ)
- [6. 動画の仕上げ](#6-動画の仕上げ)

## 1. 元動画の用意

元動画を用意するには様々な方法があります。

- 自分で撮影
- インターネットからダウンロード
- PC 画面をスクリーンキャプチャ
- I2V や T2V の動画生成

元動画の要件は長辺のサイズが `512px~1024px` 以上、フレーム数が秒間 16フレーム(`16 FPS`) 以上、長さが `5秒` 以上で、動画の要件としては低スペックで問題ありません。  
動画のサイズや長さや FPS が揃っていなくても、後で修正できます。

### 動画の注意事項

- **動きの大きい動画は、精度が低くなる傾向があります。**
- **`standing, full body` のような顔の表示面積が小さい動画は、顔が崩れやすくなります。**  

### 自分で撮影

スマホなどで動画を撮影して、何らかの手段で PC に動画を転送してください。

### インターネットからダウンロード

動画サイトからダウンロードしたり、誰かから共有された動画を入手したりです。  
動画を手軽にダウンロードできるツールなんかもあります。

今回のチュートリアルでは、[以前にも利用した](https://x.com/Zuntan03/status/1716386352508608629) 動画サイトの pexels で共有されいる [720p 縄跳び動画](https://www.pexels.com/ja-jp/video/2785536/) を VI2V してみます。

![](./img/vi2v/pexels.png)

### PC 画面をスクリーンキャプチャ

Windows の標準機能では、[`Snipping Tool`, `Xbox Game Bar`, `Microsoft Clipchamp` でスクリーンをキャプチャできます](https://licensecounter.jp/win_migration/blog/detail016/) 。  
私は `Snipping Tool` か `Xbox Game Bar` を使っています。

- `Snipping Tool` は `Win + Shift + R` で動画キャプチャできます。
	- 画質は悪くなりますが、キャプチャ矩形を指定できるのが便利です。
- `Xbox Game Bar` は `Win + Alt + R` で動画キャプチャ、`Win + G` でキャプチャ済み動画を確認できます。
	- 画質などは Windows 設定の `設定 - ゲーム - キャプチャ` から設定できます。

ニコニコ動画などスクリーンキャプチャを制限していない動画共有サイトもあります。

### I2V や T2V の動画生成

I2V や T2V の動画生成でお気に入りの動画を生成できれば、それを元に他のキャラやシチュエーションのバリエーションを生成できます。

## 2. 元動画の用意

いずれかの手段で元動画を用意できたら、[Wan Fun Control](https://huggingface.co/alibaba-pai/Wan2.1-Fun-1.3B-Control) の VI2V 用に動画の前処理をします。

VI2V の元動画では `512px~1024px` のサイズ、`16FPS` の再生速度、`81フレーム` の長さといった制約を守ると、生成する動画の品質が高まります。

動画の編集には ComfyUI を利用しますが、ComfyUI は長い動画を編集するのに適していません。  
ですので、まずは FFmpeg で動画から利用する秒数部分の動画を切り出します。

### 元動画の再生速度を変更

元動画の再生速度を変更します。再生速度の変更が不要であれば、次に進んでください。

- 動画の再生速度は `VideoTool/` にある `SetPlaySpeed.bat` で変更できます。
	- `SetPlaySpeed.bat` を実行したらコンソールウィンドウに動画をドラッグ＆ドロップして `Enter` し、再生速度を `0.5~2.0` の範囲で入力して `Enter` します。
	- [縄跳び動画](https://www.pexels.com/ja-jp/video/2785536/) ではスロー再生を解除 (25FPS > 60FPS) するために `2.0` と `1.2` で 2回実行して `x2.4` 倍速再生にしました。

### 元動画を切り出す

元動画を `16FPS` の `81フレーム` または `49フレーム` で動画を切り出します。

- `VideoTool/` にある `Cut_16FPS_81frames` か `Cut_16FPS_49frames` を実行して、コンソールウィンドウに動画をドラッグ＆ドロップして `Enter` し、切り取り開始秒数を数値で入力するか `hh:mm:ss` フォーマットで指定します。
	- **開始フレームを画像生成で参照しますので、扱いやすそうな普通の画像が開始フレームとなるように、切り取り開始秒数を調整してください。**  
	切り取った `*.webp` のサムネイルが最初の画像になります。
- 同時に保存される音声の `*.wav` ファイルは、『[5. 音声の用意](#5-音声の用意)』で使用します（無音の場合は不要）。

### 元動画の前処理

元動画の幅と高さを調整して、開始フレーム画像を取得する前処理を施します。  

- `ComfyUi.bat` を起動して `Easy/` にある `Vi2vPreprecess` ワークフローを開き、`*.webp` を読み込みます。
	- 実行すると `*.webp` を適切なサイズで保存しつつ、開始フレームの `*.png` も保存します。
		- 開始フレームの `*.png` は次の『[3. 元画像の用意](#3-元画像の用意)』で使用します。
	- 下側にある `PointsEditor` にて `Ctrl + 左ドラッグ` で矩形指定すると、動画サイズの切り抜き範囲を指定できます。
		- `PointsEditor` の下部にある `New canvas` ボタンで、矩形指定をリセットできます。

![](./img/vi2v/Crop.png)

以下は [縄跳び動画](https://www.pexels.com/ja-jp/video/2785536/) を `2.4` 倍速にして、`5.5` 秒から `16FPS` の `81フレーム` で切り出し、サイズを調整した動画と先頭フレーム画像です。

|webp 動画, 576x1024, 16FPS, 81フレーム|png 開始フレーム画像, 576x1024|
|:-:|:-:|
|![](./img/vi2v/JumpPreprocessV.webp)|![](./img/vi2v/JumpPreprocessI.png)|

## 3. 元画像の用意

開始画像と同様の構図でキャラやシチュエーションや画風などを、お好みに書き換えた画像を [EasyReforge](https://github.com/Zuntan03/EasyReforge) などで用意します。

- 手、足、顔、目、口といった、各パーツの位置が一致しているほど、VI2V 動画生成の精度が高まります。
- `img2img` ではなく、`txt2img` と ControlNet で構図を寄せたほうが、書き換えの自由度が高まります。
- **動きが激しく顔の書き換えが多い場合は、実写調や [`Uncanny valley`](https://civitai.com/models/507472?modelVersionId=1413921) のような 2.5D 調に寄せたほうが精度が高くなります。**
- 不要なモノが映り込んでいる場合は、`EasyReforge` 付属の `LamaCleaner.bat` での削除が便利です。

今回は ControlNet の `Tile` で強力に絵を寄せつつ、`Tile` 後も `AnyTest` で補助しながらガチャりました。  
`Starting/Ending Control Step` は、お好みで調整してください。

|Tile, `0` から `0.2~0.3` まで|Anytest, Tile 後から `0.4~0.6` まで|
|:-:|:-:|
|![](./img/vi2v/CnTile.png)|![](./img/vi2v/CnAny.png)|


|png 開始フレーム画像, 576x1024|**この動画は動きが激しく、精度を高めるのが難しいです。**|
|:-:|:-:|
|![](./img/vi2v/JumpPreprocessI.png)||

- ちょっと古いですが参考記事です。
	- 『[anystyle 系 ControlNet で構図再現](https://github.com/Zuntan03/EasySdxlWebUi/wiki/anystyle-%E7%B3%BB-ControlNet-%E3%81%A7%E6%A7%8B%E5%9B%B3%E5%86%8D%E7%8F%BE)』
- ポン出しで満足する画像が得られなくても、部分書き換えで確実に理想へ寄せることもできます。
	- 『[ControlNet inpaint & anytest で部分書き換え](https://github.com/Zuntan03/EasySdxlWebUi/wiki/ControlNet-inpaint-&-anytest-%E3%81%A7%E9%83%A8%E5%88%86%E6%9B%B8%E3%81%8D%E6%8F%9B%E3%81%88)』
	- 『[複数キャラ画像の生成](https://github.com/Zuntan03/EasySdxlWebUi/wiki/%E8%A4%87%E6%95%B0%E3%82%AD%E3%83%A3%E3%83%A9%E7%94%BB%E5%83%8F%E3%81%AE%E7%94%9F%E6%88%90)』


![](https://raw.githubusercontent.com/wiki/Zuntan03/EasyReforge/Sample/CheatSheet/Txt2ImgInpaint.webp)

[EasyReforge](https://github.com/Zuntan03/EasyReforge) をそろそろ大規模更新したいので、後で書き換えるかもしれません。

## 4. VI2V 動画生成

**以下、調査中＆準備中**

`Easy/` にある `Kijai_Vi2v` ワークフローで生成します。

- `動きを指定する動画を読み込む` で元動画読み込み、`見た目を指定する画像を読み込む` で開始フレーム画像の改変画像を読み込み、プロンプト（マルチリンガル対応で日本語入力可能？）を入力して `実行` で生成。
- 開始画像の影響度を高めたい場合は、`開始画像の強度` を `1.4` あたりに設定。
- `WanVideo Encode` でメモリ不足になる場合は、`長辺、メモリ不足で削減` を `768~512` に下げる。
- 元動画の影響度を低めたい場合は、`動画コントロールネットの終了 0.3~1` を `0.3` あたりに下げる。
- 元動画の大まかな動きを拾いたい場合は `デプス`、デティールを拾いたい場合は `キャニー`、大まかな動きと細部を拾いたい場合は `デプス＋反転キャニー`。
- 元動画の大まかな動きを強調したい場合は `動画コントロールネットの後処理` の `二乗で強調`、`デプス` 系で細部を取り込まない場合は `ガウスぼかし`。
- **絵の内容を別物にするなら `開始画像の強度` を `1.4`、`動画コントロールネットの終了` を `0.3`、`デプス` & `ガウスぼかし` あたり。**
	- オプション: `二乗で強調`。
- ガチャで当たりの動画を生成できたら、それを再度 `動きを指定する動画を読み込む` に指定して生成すると、精度向上。
	- **当たりの動画に添わせるなら `動画コントロールネットの終了` を `1` で、 `キャニー` や `デプス＋反転キャニー`。**

## 5. 音声の用意

### 音声の生成

[`Spaces for Audio / Voices`](https://huggingface.co/collections/John6666/spaces-for-audio-voices-6678f5bd5f7d5c8af78f2807) の T2S スペースなど。

### 音声をコラージュ

1. `Easy/` の `AudioSeparation` で `Vocal` を分離。
2. [`Spaces for Audio / Voices`](https://huggingface.co/collections/John6666/spaces-for-audio-voices-6678f5bd5f7d5c8af78f2807) の音声入力を受け付けるスペースなど。
	- Audio Upload 例
	[1](https://huggingface.co/spaces/Kit-Lemonfoot/vtuber_rvc_models)
	[2](https://huggingface.co/spaces/skytnt/moe-tts)、TTS 例
	[1](https://huggingface.co/spaces/spow12/Style_Bert_VITS2_Demo_visual-novel)
	[2](https://huggingface.co/spaces/ORI-Muchim/BlueArchiveTTS)
	[3](https://huggingface.co/spaces/litagin/sbv2_chupa_demo)、
	[Stable Audio](https://huggingface.co/spaces/artificialguybr/Stable-Audio-Open-Zero)、
	[Audio separator](https://huggingface.co/spaces/r3gm/Audio_separator)
3. `Easy/` の `AudioCombine` で平均や加算。
	- `AudioCombine` の `Expected all tensors to be on the same device, but found at least two devices, cuda:0 and cpu!` エラーは、素材を `AudioSeparation` に通せばとりあえず回避できる。要修正。

## 6. 動画の仕上げ

1. アップスケール
2. ラベル付け
3. フレーム補間 & mp4変換
