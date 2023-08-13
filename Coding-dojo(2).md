# Coding Dojoについて

[[Coding Dojoガイドライン]] 作成しました

## レポジトリ

https://github.com/hamamatsu-rb/coding-dojo に 25_user1_user2 というフォルダを作成し、その中でコードを作成してください


# 課題
おれの/あたしのLTSVライブラリを作ろう

## 参考

LTSVってなんですか? 

* [LTSV.org](http://ltsv.org/)
* [LTSV FAQ](http://d.hatena.ne.jp/naoya/20130209/1360381374)


## 課題内容

1. 今回の[ATNDアンケートCSV(これ)](https://github.com/hamamatsu-rb/coding-dojo/tree/master/25_data)をLTSVファイルにしてください。ワンライナーでもOK
    * labelはname,comment,status,lt,places,newplace,movies,popular,open,date
    * 改行を含むフィールドやヘッダ行の1行目を削除したデータから初めても構いません
2. 以下の機能を持ったLTSVクラスを作成してください。
    * 1のLTSVファイルを読み込める
    * 読み込んだデータをHashで返すことができる
3. 1行目にはラベルがあり、2行目には値がならんでいるCSVファイルを読み込みLTSVファイルとして出力できるようにクラスを改造してください