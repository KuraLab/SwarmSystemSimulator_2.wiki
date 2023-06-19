# 配列，行列操作系
### repelem
[https://jp.mathworks.com/help/matlab/ref/repelem.html](https://jp.mathworks.com/help/matlab/ref/repelem.html)

配列の各要素を指定回数分繰り返す．

例）
```MATLAB=
>> repelem([1 2 3],[3 3 5])

ans =

     1     1     1     2     2     2     3     3     3     3     3
```
### permute
[https://jp.mathworks.com/help/matlab/ref/permute.html](https://jp.mathworks.com/help/matlab/ref/permute.html)

配列の次元並び替え．状態変数の各次元が[エージェント番号,空間次元,時刻]だったりするのを，描画とかのために[時刻,空間次元,エージェント番号]に直したりするのに便利．
