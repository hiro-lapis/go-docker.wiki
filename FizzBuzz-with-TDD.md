# TDD で作る fizzbuzz

## TDD とは

Test Driven Development(テスト駆動開発)

-   やるべきことを TODO リストとして書き出す
-   RED:失敗するテストを書く
-   GREEN:テストを通るような最初限のコードを書く
-   REFACTOR:コードの重複を削除する(リファクタリング)
-   上記 3 つを繰り返す

## 前提知識

### Fizzbuzz とは

英語圏発祥の言葉遊び
簡単なルールで、コードによる実装を通してプログラミングの初歩を学べる

-   3 の倍数のとき: Fizz と返す
-   5 の倍数のとき: Buzz と返す
-   3,5 両方の倍数のとき: FizzBuzz と返す
-   いずれにも該当しないとき: 数をそのまま返す

### go のテストコードについて

-   [testing](https://pkg.go.dev/testing)
-   go は package と同階層に test ファイルを作る
-   package ファイルと test ファイルの package 名は同じにする
-   test ファイルは <file_name>\_test
-   テスト実行コマンド `go test -v ` でテストを実行

## 手順

### 最初の AG 　まで

#### 1.TODO リストを書き出す

今回は fizzbuzz_test.go にコメント

```
// 3の時はFizzになるか
// 5の時はBuzzになるか
// 15の時はFizzBuzzになるか
// 7の時は7になるか
```

#### 2.テストファイル作成

```
mkdir fizzbuzz
touch fizzbuzz.go
touch fizzbuzz_test.go
```

#### 3.テストコード実装

```
package main

import "testing"

func TestFizzbuzz(t *testing.T) {
	v := Fizzbuzz(3)

	if v != "Fizz" {
		t.Error("Expected Fizz", v)
	}
}
```

#### 4.テスト実行

terminal で fizzbuzz_test.go のディレクトリまで移動し、`go test -v `

```
/go/src/app/fizzbuzz # go test -v
main.go:1:1: expected 'package', found 'EOF'
```

expected (期待したこと): package と 実際の値 EOF が表示される

#### 5.declaration(packagea) を追加

fizz_buzz.go に下記を追加

```
package main
```

で、再度テスト実行

```
# go_docker/fizzbuzz [go_docker/fizzbuzz.test]
./main_test.go:6:7: undefined: Fizzbuzz
FAIL    go_docker/fizzbuzz [build failed]
```

#### 6. 関数を最低限の関数を作成

fizz_buzz.go に**最低限のコード**を書く

```
func Fizzbuzz(i int) string {
	return "Fizz"
}
```

再度テスト実行

```
/go/src/app/fizzbuzz # go test -v
=== RUN   TestFizzbuzz
--- PASS: TestFizzbuzz (0.00s)
PASS
ok      go_docker/fizzbuzz      0.012s
```

テストが全てパスすることをオールグリーン AG といったりする

### 5 の倍数の動作の追加

#### 1.テストケースを追加する

5 の倍数が与えられた時に Buzz を返す のテストケースを追加

```
v = Fizzbuzz(5)
if v != "Buzz" {
    t.Error("Expected Buzz", v)
}
```

テスト実行 ↓

```
/go/src/app/fizzbuzz # go test -v
=== RUN   TestFizzbuzz
    main_test.go:15: Expected Buzz Fizz
--- FAIL: TestFizzbuzz (0.00s)
FAIL
exit status 1
FAIL    go_docker/fizzbuzz      0.010s
```

#### 2.アプリケーションのコードをテストが通るように修正

これまた最小限に変更を加える

```
func Fizzbuzz(i int) string {
	if i%5 == 0 {
		return "Buzz"
	}
	return "Fizz"
}
```

テスト実行 ↓

```
/go/src/app/fizzbuzz # go test -v
=== RUN   TestFizzbuzz
--- PASS: TestFizzbuzz (0.00s)
PASS
ok      go_docker/fizzbuzz      0.012s
```

### 15 の倍数の動作の追加

####　 1.テストケースの追加
fizzbuzz_test.go に 15 の倍数のテストケースを追加

```
// 15の時はFizzBuzzになるか
v = Fizzbuzz(15)
if v != "FizzBuzz" {
    t.Error("Expected FizzBuzz", v)
}
```

テスト実行

```
/go/src/app/fizzbuzz # go test -v
=== RUN   TestFizzbuzz
    main_test.go:21: Expected FizzBuzz Buzz
--- FAIL: TestFizzbuzz (0.00s)
FAIL
exit status 1
FAIL    go_docker/fizzbuzz      0.011s

```

#### 2.15 の倍数の処理を追加

15 の時の処理の追加

```
func Fizzbuzz(i int) string {
	if i%5 == 0 {
		return "Buzz"
	}
	if i%15 == 0 {
		return "FizzBuzz"
	}
	return "Fizz"
}
```

テストを実行

#### 3.Green になるよう修正

期待通りに動いてないことがわかるので、修正する

```
func Fizzbuzz(i int) string {
	if i%15 == 0 {
		return "FizzBuzz"
	}
	if i%5 == 0 {
		return "Buzz"
	}
	return "Fizz"
}
```

テスト実行。無事 AG になったことを確認

```
/go/src/app/fizzbuzz # go test -v
=== RUN   TestFizzbuzz
--- PASS: TestFizzbuzz (0.00s)
PASS
ok      go_docker/fizzbuzz      0.012s
```

###　 FizzBuzz に該当しないケースの実装

####　 1.テストケースを追加

```
// 7の時は7になるか
v = Fizzbuzz(7)
if v != "7" {
    t.Error("Expected 7", v)
}
```

```
/go/src/app/fizzbuzz # go test -v
=== RUN   TestFizzbuzz
    main_test.go:27: Expected 1 Fizz
--- FAIL: TestFizzbuzz (0.00s)
FAIL
exit status 1
FAIL    go_docker/fizzbuzz      0.012s
```

#### 2.追加実装

3 の時の早期 return を追加
いずれにも該当しないケースはキャストした文字列を返す

```
func Fizzbuzz(i int) string {
	if i%15 == 0 {
		return "FizzBuzz"
	}
	if i%5 == 0 {
		return "Buzz"
	}
	if i%3 == 0 {
		return "Fizz"
	}
	return strconv.Itoa(i)
}
```

テスト実行
せっかくなのでカバレッジをとる `go test -v -cover`

```
=== RUN   TestFizzbuzz
--- PASS: TestFizzbuzz (0.00s)
PASS
coverage: 100.0% of statements
ok      go_docker/fizzbuzz      0.005s

```

### まとめ

-   イテレーティブな開発
-   インクリメンタルな設計

### 資料

[TDD のこころ](https://www.slideshare.net/t_wada/the-spirit-of-tdd)
