# Q&Aおよび修正
ブロックチェーン・プログラミングの記載内容に関するQ&A及び修正です。

## Chapter 1

### P.5 Bitcoin Coreのチェックアウトコマンドの訂正

Bitcoin Coreのv0.14.2をチェックアウトするコマンドですが以下のコマンドが正になります。

（誤）
```
$ git checkout -b 0.14.2
```

（正）
```
$ git checkout -b 0.14.2 refs/tags/v0.14.2
```

### bitcoin-cliを使用している箇所で`-testnet`が抜けていてtestnetに接続できない。  
書籍ではP11のbitcoin.confに`testnet=3`を指定しているため、明示的に`-testnet`を指定しなくても、testnetに繋がるようになっています。もし`-testnet`を付与しないとうまくいかない場合は、bitcoin.confの設定を確認してみてください。

## Chapter 5

### P.114 難易度ターゲット比較のコードの訂正
（誤）
```
dhash(blockheader).hex < terget(difficulty_target).hex
```
（正）
```
dhash(blockheader).hex < terget(difficulty_target)
```