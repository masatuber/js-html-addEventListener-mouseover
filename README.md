# マウスオーバーイベント

JavaScriptでボタンクリックやキー入力などのイベントを検知し、指定した処理（関数）を実行するメソッド

```text
全てのイベントを見るには数があまりに多すぎるため、今回はよく使われるものをいくつか抜粋して紹介します。

【Window】
load … コンテンツのロードが完了した時
resize … 画面のサイズが変わった時
blur … ウィンドウからフォーカスが外れた時
focus …. ウィンドウにフォーカスが当たった時

【Document】
DOMContentLoaded  … DOMの読み込みが完了した時
scroll … 画面をスクロールした時
【Element】

click … 要素がクリックされた時
dblclick … 要素がダブルクリックされた時
contextmenu … 要素が右クリックされた時
mousedown … マウスボタンが押された時
mouseup … マウスボタンを押した状態から離した時
mouseover … マウスが要素の上にある時
mouseout … マウスが要素から離れた時
mousemove … マウスが要素の上で移動した時
submit … submitボタンが押された時
reset … フォームの内容がリセットされた時
change … フォームの選択状態や入力内容が変更された時
keydown … キーを押した時
keyup … キーを押した状態から離した時
keypress … キーを押している状態の時
```
style.backgroundColorはCSSリファレンスプロパティのが使用可能

[CSS プロパティ](https://developer.mozilla.org/ja/docs/Web/CSS/Reference/Properties)