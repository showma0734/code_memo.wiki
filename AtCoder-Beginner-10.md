# 【AtCoder】練習10問

https://atcoder.jp/contests/abs


### 問0:abcとs

```
a = gets.to_i
b,c = gets.chomp.split.map(&:to_i)
s = gets.chomp
puts "#{a+b+c} #{s}"
```

*gets.chomp.split.map(&:to_i)でスペースを空けて入力した際に複数の数値をとることができる。


### 問1:責は奇数か偶数
```
a,b = gets.chomp.split.map(&:to_i)
puts (a*b).even? ? 'Even' : 'Odd'
=begin
if (a*b).even? == true
    puts "Even"
else
    puts "Odd"
end
=end
```
 

*xx ? yy : zz .. .if xx then yy else zz end と同じ意味。



### 問2:3つの1or0
```
nums = gets.chomp.split("").map(&:to_i)
puts nums.sum
#puts nums.inject(0){ |cnt,n| cnt += n }
```

*split(“”)...数字を分ける  例)22 =>[2,2]

*sum...要素の合計を返す。例えば [e1, e2, e3].sum は init + e1 + e2 + e3 を返す。

ブロックが与えられた場合、加算する前に各要素にブロックが適用される。
配列が空の場合、initを返します。

*inject...たたみこみ演算を行う。



### 問3:Ｎ個の偶数何回割れるか
```
num = gets.to_i
nums = gets.chomp.split.map(&:to_i)
sum = 0
while nums.all?(&:even?) do 
    sum += 1
    #sum = sum.succ
    nums = nums.map{ |n| n/2 }
end
puts sum
```

*all? ...すべての要素が真である場合に true を返す。偽である要素があれば、ただちに false を返す。ブロックを伴う場合は、各要素に対してブロックを評価し、すべての結果が真である場合に true を返す。ブロックが偽を返した時点で、ただちに false を返す。

*succ...self(object) の「次の」文字列を返す



### 問4:硬貨の枚数とX円が何通りか
```
a,b,c,x = 4.times.map {gets.to_i}
sum = 0
(0..a).each do |an|
    (0..b).each do |bn|
        (0..c).each do |cn|
            sum += 1 if an*500 + bn*100 + cn*50 == x
        end
    end
end
 
=begin
for num1 in 0..a do
    for num2 in 0..b do
        for num3 in 0..c do
            sum += 1 if num1*500 + num2*100 + num3*50 == x
        end
    end
end
=end
 
puts sum
```

*times...self 回だけ繰り返す。 self が正の整数でない場合は何もしない。
ブロックパラメータには 0 から self - 1 までの数値が渡される。

*複数の値を与えたいとき 例)5.times.map{ gets.to_i }  



### 問5:1以上n以下の整数の桁がa以上b以下であるものの総和
***分からなかったため、答えを参照**
```
n,a,b = gets.chomp.split.map(&:to_i)
 
def n_sum(n)
    sum = 0
    while n > 0 do 
        sum += n % 10
        n /= 10
    end
    sum
end
 
ns = (1..n).map{ |i| [i,n_sum(i)]}.select{ |i| a <= i[1] && i[1] <= b }
      .inject(0){ |sum, i| sum + i[0] }
puts ns
```

*桁の計算方法...
```
while n > 0 do   #0=0で終了
     sum += n % 10   #sum(=0)にnを足し、10の余りを取り、1の桁を取り出している
     n  /= 10   #nを10で割り、10の位を取り出している、2桁だと2週目で0になる
 end
 sum   #1と10の桁の値の和
```

*select..各要素に対してブロックを評価した値が真であった要素を全て含む配列を返す。真になる要素がひとつもなかった場合は空の配列を返す。




### 問6:カードゲーム
```
n = gets.to_i
as = gets.chomp.split.map(&:to_i)
alice = 0
bob = 0
until as.empty? do
    as.delete(as.max) if alice += as.max
    break if as.empty?
    as.delete(as.max) if bob += as.max
end
puts (alice - bob)
```

*until as.empty? do で存在しているという条件でループすることができる。

*max...最大値をとる。 ⇔ min

*delete...delete()で対象の値を消去できる。



### 問7:鏡餅
```
n = gets.to_i
ns = n.times.map { gets.to_i }
puts ns.uniq.length
```

*uniq...配列から重複した要素を取り除き、新しい配列を返す。

*length,size,count



### 問8:お年玉
```
n,y = gets.chomp.split.map(&:to_i)
a,b,c = -1, -1, -1
(0..n).each do |x|
    (0..(n-x)).each do |z|
        v = n - x - z
        if x * 10000 + z * 5000 + v * 1000 == y
            a,b,c = x,z,v
        end
    end
end
 
puts "#{a} #{b} #{c}"
```

*each文の繰り返し記法

*初めに値を入れておいて、条件に応じて値を変えさせることを学んだ。




### 問9:白昼夜

***分からなかったため、答えを参照**

```
s = gets.chomp
ts = ["dream", "dreamer", "erase", "eraser"]
until s.empty? do   #ループ
   reduced = false
   ts.map do |t|
      if s[-t.size, t.size] == t
         s = s[0..-t.size - 1]   #後ろから単語を取得、sは前の単語のみになる
         reduced = true
         break
      end
   end
   unless reduced
      puts "NO"
      exit 0   #終了
   end
end
puts "YES"
```

*unless <=> if

*exit 0 ...強制的にプログラムを終了させる

*s[0..-n]...sの0から後ろからn番目までを取得

*s[-n,m]...後ろからn番目からm個取得

### *別の方法

```
def daydream(s)
    s = s.gsub(/dream/,"").gsub(/dreamer/,"").gsub(/erase/,"").gsub(/eraser/,"")
    puts s.length == 0 ? "YES" : "NO"
end

s = gets.chomp
daydream(s)
```
*gsub...文字列でpatternにマッチする部分を全てを文字列replaceで置き換えた文字列を新しく生成し返す

例）p "abcdef".gsub(/de/,"!!") => "abc!!f"

### 問10:Traveling
***分からなかったため、答えを参照**
```
def traveling(t2,x2t,y2)
    t1,x1,y1 = 0,0,0
    t = t2 - t1
    d = (x2 - x1).abs + (y2 - y1).abs
    if d <= t && (t - d).even?
        t1 = t2
        x1 = x2
        y1 = y2
    else
        puts "NO"
        exit
    end
end

number = gets.to_i
number.times do
    t2,x2,y2 = gets.chomp.split(" ").map(&:to_i)
    traveling(t2,x2,y2)
end
puts "YES"
```
*abs...絶対値をとる




