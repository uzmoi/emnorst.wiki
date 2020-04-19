Welcome to the reiyayakko-core wiki!

半分自分用に書いてます。  
Underscoreのようなユーティリティーライブラリです。  
現在計算関係、オブジェクト、その他ユーティリティー機能があります。

## math
計算関係の関数群。
ビルドインオブジェクトと違い大部分にBigIntが使用できる。

### rei.math.abs
### rei.math.min
### rei.math.max
BigIntが使える以外ビルドインオブジェクトと同じ。

### rei.math.diff
2つの引数の絶対値の差。

### rei.math.factorial
引数の階上を返します。

### rei.math.fibonacci
フィボナッチ数列を返すES6ジェネレーター。  
引数は打ち止め回数。指定しない場合Infinity。  
無限に照れエータなので注意。

```javascript
for(const fibonacci of rei.math.fibonacci(10)){
    console.log(fibonacci);
}
// > 1n
// > 1n
// > 2n
// > 3n
// > 5n
// > 8n
// > 13n
// > 21n
// > 34n
// > 55n
```

### rei.math.fibonacci$
引数番目のフィボナッチ数を返します。  
Math.sqrtを使用しているためBigInt使用不可。

### rei.math.isPrime
引数が素数かどうかの判定。数値以外は全てfalse。  
Math.sqrtを使用しているためBigInt使用不可。

### rei.math.prime
Promiseを返す。  
引数を素因数分解し配列としてthenに渡す。  
引数が数値でない場合rejectする。  
Math.sqrtを使用しているためBigInt使用不可。

```javascript
rei.math.prime(argment)
    .then(console.log)
    .catch(console.error);

// argment: 12345678
// > [2, 3, 3, 47, 14593]

// argment: null
// > Error: Only the numerical value can be factorized
//    ...

```

## object
### rei.object.has
オブジェクトのプロパティーが存在するかの判定。
`Object.hasOwnProperty.call`と同じ。

### rei.object.allKeys
オブジェクトのすべてのプロパティーのキーを取得して配列にして返します。

### rei.object.watch
オブジェクトのプロパティーが変更された際に、コールバック関数を実行します。

### rei.object.watchStop
rei.object.watchで監視されているプロパティーの監視を解除します。

```javascript
const hoge = {
    huga: "ほげほげ(´-ω-`)"
};

rei.object.watch(hoge, "huga", (newValue)=>{
    console.log(`newValue: ${newValue}`);
});

hoge.huga = "ふがふが(´·ω·｀)";
// > newValue: ふがふが(´·ω·｀)

rei.object.watchStop(hoge, "huga");

hoge.huga = "ぴよぴよ( ﾟДﾟ  )";
```

## utility
### rei.utility.isNull
### rei.utility.isUndefined
### rei.utility.isNullorUndefined
そのまんま。

### rei.utility.isRegExp
正規表現判定。

### rei.utility.isObject
typeofがfunctionもしくはobjectかつnullでなければtrue。

### rei.utility.isEmpty
オブジェクトの空判定。
