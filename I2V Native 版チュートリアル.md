Native 版の Wan 動画の生成環境で、画像から動画を生成します。

問題が発生したら『**[トラブルシューティング](https://github.com/Zuntan03/EasyWanVideo/wiki/%E3%83%88%E3%83%A9%E3%83%96%E3%83%AB%E3%82%B7%E3%83%A5%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0)**』を確認ください。  
知りたいことについてチュートリアルでの説明がなかった場合は『**[よくある質問と回答](https://github.com/Zuntan03/EasyWanVideo/wiki/%E3%82%88%E3%81%8F%E3%81%82%E3%82%8B%E8%B3%AA%E5%95%8F%E3%81%A8%E5%9B%9E%E7%AD%94)**』を確認ください。

## 必要なファイルのダウンロード

ダウンロードに時間が掛かるのため、先にサンプルをダウンロードします。
サンプルの内容を確認中に必要なファイルをダウンロードします。

1. EasyWanVideo のインストール先にある、`Sample/_Download.bat` を実行してサンプルをダウンロードします。
2. `Download/Native_I2v.bat` を実行しつつ、ダウンロードの待ち時間に `Sample/*.mp4` でどんな動画を生成できるのかを確認します。
	- サンプルでは主に [Wan 用 LoRA](https://civitai.com/search/models?baseModel=Wan%20Video&modelType=LORA&sortBy=models_v9) を使って動きを制御しています。

## ワークフローからの生成

必要なファイルのダウンロードが完了したら、`ComfyUi.bat` を立ち上げて実際に生成してみます。

1. 左側ツールバーの 📂 から `Easy/` を開いて、`Native_I2v` のワークフローを開きます。
	- このワークフローは更新時に最新状態となります。
		- 編集する場合はメニューの `ワークフロー`-`名前を付けて保存` で別名で保存してください。
		- エクスプローラで `Worlflow/Easy/*.json` を `Workflow/` 以下のフォルダにコピーして利用することもできます。
2. `画像を読み込む` ノードで動画の元画像を読み込みます。
3. `プロンプト入力` ノードでプロンプトを入力します。
	- **下部の `Select to add LoRA` で LoRA を利用できます。**
	- 720p 用の LoRA を利用する場合は、動画サイズの長辺を 720 pixel 以上にして、Wan のモデルを 480p 用から 720p 用に切り替えてください。
4. `動画の長辺の長さ` と `フレーム数` のノードで、動画の大きさと長さを指定します。
5. 右上の `実行` ボタンで生成を開始します。

**SageAttention を利用できない場合は、`SageAttension 切り替え` ノードで無効にします。**

**生成した動画はまだ素材です！お好みの動画を生成できたら、『[動画の仕上げチュートリアル](https://github.com/Zuntan03/EasyWanVideo/wiki/%E5%8B%95%E7%94%BB%E3%81%AE%E4%BB%95%E4%B8%8A%E3%81%92%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB)』に進みます。**

## サンプルの参照

サンプルは Kijai 版で生成されているため、Native 版ワークフローでそのまま利用することはできません。

ComfyUI のブラウザのタブを複製してサンプルの `*.png` を読み込むことで、プロンプトや利用している LoRA を参考にすることはできます。  
しかし、サンプラやスケジューラの時点で互換がありませんので、原則として同様の生成結果は期待できません。

## お手軽 LoRA 駆動動画生成

1. Civitai などで [気になる Wan 用 LoRA](https://civitai.com/search/models?baseModel=Wan%20Video&modelType=LORA&sortBy=models_v9) を探します。
2. [EasyReforge](https://github.com/Zuntan03/EasyReforge) などで Civitai サンプル動画に似た画像を生成します。
	- 荒い画像でよいので構図参考用画像を用意して、Anytest などの ControlNet を `Ending Control Step: 0.1 ~ 0.3` ぐらいで軽く使うと楽です。
3. ダウンロードした LoRA を `Model/loras/` 以下に保存し、LoRA 作者のプロンプトを利用しつつ動画を生成します。
	- Wan では T2V 用の LoRA が I2V でも一定の動作をすることが多いようです。
