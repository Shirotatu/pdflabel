# PDFラベルメーカー

## プロジェクト概要
テキストを入力し、ラベル用紙に合わせたPDFを生成するWEBアプリケーション。

## 技術仕様
- HTML + js（サーバー不要、ブラウザのみで動く）
- PDF生成にはjsPDFライブラリを使う（CDNから読み込む）
- 日本語テキスト対応のためhtml2canvas（CDN）を併用する
  - html2canvas でA4ページをキャプチャ → jsPDFに画像として貼り付ける方式
  - フォントはGoogle Fonts（Noto Sans JP）を使用

## CDN
- jsPDF: https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js
- html2canvas: https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js
- Google Fonts: https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400&display=swap

## ラベルの仕様
- 用紙サイズ： A4（210mm × 297mm）
- 余白（上下左右）を設定できる（デフォルト: 各5mm）
- ラベルのサイズ（幅 × 高さ）を設定できる（デフォルト: 90mm × 30mm）
- ラベルの間の余白（水平・垂直）を設定できる（デフォルト: 各2mm）
- テキストを入力し、すべてのラベルに同じ内容を印字する
- フォントサイズを設定できる（デフォルト: 12pt）
- 行数・列数は用紙サイズ・ラベルサイズ・余白・間隔から自動計算する
- ラベルには常に枠線（border）を表示する
- テキストはラベル内で縦横中央揃え、複数行（改行）に対応する
- 出力ファイル名: labels.pdf

## コーディング規約
- コメントは日本語で書く
- 1つのHTMLファイルにまとめる（外部CSSや外部JSファイルは作らない）

## 作業ルール
- 変更前に必ずgit commitすること