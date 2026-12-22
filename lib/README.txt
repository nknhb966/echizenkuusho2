越前・空書 ─ lib フォルダ（ライブラリの予備）

このフォルダは index.html と同じ場所に、フォルダごと置いてください。
  例）index.html
      lib/three.module.min.js
      lib/ARButton.js
      lib/qrcode.module.js

index.html は、まずこのフォルダのファイルを読み込みます。
ここに無い・読めないときは、インターネット上の配布元（unpkg → jsdelivr など）から読み込みます。
会場のネットワークで配布元（CDN）がふさがれていても、このフォルダがあれば動きます。

ファイル                 中身                                   ライセンス
three.module.min.js      three.js r160（3D表示）                MIT（Copyright 2010-2023 Three.js Authors）
ARButton.js              three.js r160 の ARButton（AR の入口）   MIT（同上）
qrcode.module.js         qrcode-generator 1.4.4（QRコード作成）   MIT（Copyright (c) 2009 Kazuhiko Arase）
                         ※ ES モジュールとして読めるよう、最後に「export default qrcode;」を1行追記

three.js のバージョンを上げるときは、index.html の LIB_THREE・LIB_ARBUTTON の URL と、
このフォルダの2ファイルを同じバージョンにそろえてください。
ライセンスの本文は LICENSES.txt にあります（フォルダごと いっしょに置いてください）。
QRコードは株式会社デンソーウェーブの登録商標です。
