# 4/8

### 問8: eachを使わず違う処理 & 全ての組み合わせを出力

問題: https://atcoder.jp/contests/abs/tasks/abc085_c

コード: https://github.com/showma0734/code_memo/blob/master/atcoder8.rb
```
def otoshidama(n,y)
  return "-1 -1 -1" if combination(n, y).flatten.all?{|num| num == nil}
  nums = combination(n, y).flatten.select{|num| num != nil}
  arr = Array.new
  until nums.empty? 
    three = nums.shift(3)
    arr << three
  end
  arr 
end

def combination(n, y)
  (0..n).map do |ay|
    (0..n-ay).map do |by|
      (0..n-ay-by).map do |cy|
        if ay * 10000 + by * 5000 + cy * 1000 == y
          a, b, c = ay , by, cy
        end
      end
    end
  end
end

#add test
puts otoshidama(9, 45000) == [[0, 9, 0], [1, 7, 0], [2, 5, 0], [3, 3, 0], [4, 0, 5], [4, 1, 0]]
puts otoshidama(10, 10000) == [[0, 0, 10], [0, 1, 5], [0, 2, 0], [1, 0, 0]]
#true
```
* mapでyと重なる全ての組み合わせを出し、flattenで平らにし、nil以外の数字をselectで配列化し、shift(3)で前から3つずつ空の配列に入れ、全ての組み合わせを出力した。

### 問9,問10コード書き直し & test追加

https://github.com/showma0734/code_memo/blob/master/atcoder9.rb

https://github.com/showma0734/code_memo/blob/master/atcoder10.rb

# 4/7

### 問6: until empty?を使わない、ループ処理ではない書き方
```
def cardgame(n,*cards)
  alice,bob = 0,0
  cards = cards.sort.reverse
  alice = cards.select.with_index{|num, idx| idx.even? }.sum
  bob = cards.select.with_index{|num, idx| idx.odd? }.sum
  p alice - bob
end


#add test
puts cardgame(100, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1) == 0
puts cardgame(101, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1) == nil
puts cardgame(2 , 3, 4, 5) == nil

```
* 一度sort.reverseして大きい値順に並び変え、indexの数値が2で割り切れる要素をalice、１余る要素をbobのカードとして、その合計値を出し、それらを引いた。

* with_index..生成時のパラメータに従って、要素にインデックスを添えて繰り返す。インデックスは0から始まる。offset引数を受け取る。each_with_indexは受け取らない。



### 問7: uniqメソッドを使わない実装、テスト追加
```
def kagamimochi(n,*mochi)
  mochi.sort!
  mochi.select.with_index{|m,i| m != mochi[i + 1]}.length
  #mochi.uniq.length
end


#add test
puts kagamimochi(100, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1) == 1
puts kagamimochi(101, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1, 1) == nil
puts kagamimochi(2,1) == nil
#all true
```

*一度ソートして、インデックスを付け、隣の値と重なっていないものをselectして配列を作り直し、要素の数を数える形式にした。

# 問8: each 以外の書き方 途中

