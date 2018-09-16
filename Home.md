# V1
バックトラック法を用い、単語の末尾と別の単語の先頭が一致した場合、それらの単語を結合していく。
## 不具合
* 全ての生成されたしりとりにおいて、最後に追加された単語(a→b→cと続いている時のcのこと)が画面に出力されない、また、しりとり例としてranklistに報告されない...28,29行目にある画面出力とranklist報告の命令は、その単語の後にさらに何かしらの単語が続く時にのみ実行されるため、しりとりの最後の単語はこの命令を実行できない。

# V2
バックトラック法を用いるところは同じだが、単語が自らの後に続く単語を予め把握し「インデックス」とし、バックトラック法での探索時にはそのインデックスを用いることで探索回数を減らし高速化に努める。
## 疑似コード
### Load File
1. Open text file
2. For row in the file, register the row as one word.
### Make Index
* For _w1_ in words and for _w2_ in words, If last letter of _w1_ and first letter of _w2_ mach, register _w2_ in _w1_.
### Make Shiritori
1. For _w1_ in words
2. If _w1_ doesn't have any available words matched to it, return.
2. For _w2_ in available words mached to _w1_
3. Make 