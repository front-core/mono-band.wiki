# MONO BAND（仮）概要

### 目指すもの

* ゲーム感覚で気軽に皆んで遊べる楽器アプリ
* 本格的な楽器アプリを目指してる訳ではない
* デバイス機能をフル活用したい（センサー系）
* 超クリエイティブな UI/UX（WebGL 使えるし）

### 参考になるアプリ

* [Chrome Experiments - "JAM with Chrome" by Google](http://www.chromeexperiments.com/detail/jam-with-chrome/)
* [Chrome Experiments - "Racer" by Google](http://www.chromeexperiments.com/detail/racer/)

### 主要テクノロジー

* Web Audio (HTML5 Feature)
* WebSocket (HTML5 Feature) 
* WebGL (Powered by CocoonJS)
* HTML5 Device API (Powered by CocoonJS)

### Web Audio 関連の参考になるサイト

* [Web Audio/MIDI Demo List | W3C Audio WG](http://webaudio.github.io/demo-list/)
* [Web Audio Demos](http://webaudiodemos.appspot.com/)
* [Samples | Web Audio API](http://webaudioapi.com/samples/)
* [Chrome Experiments - Audio](http://www.chromeexperiments.com/tag/audio/)
* [Web Music時代到来！楽器、ツールは自分で作ろう!? : 藤本健の“DTMステーション”](http://www.dtmstation.com/archives/51885085.html)

### 音源サイト

* [Free music samples: download loops, hits and multis | 47,657 free sample downloads | MusicRadar](http://www.musicradar.com/news/tech/free-music-samples-download-loops-hits-and-multis-217833)

### 音源使い方

* Drum は音源そのまま使えば良い
* Guitar / Keyboard 系は音源をサンプラーとして

### 楽器の種類

* Lead Guitar
* Rhythm Guitar
* Bass Guitar
* Keyboard
* Drum

### 調査が必要なもの

* Web Audio サンプラー作り方
* CocoonJS で使える HTML5 デバイスセンサー
* WebSocket マルチプレイ作り方