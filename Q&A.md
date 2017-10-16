# Q&Aおよび修正
ブロックチェーン・プログラミングの記載内容に関するQ&A及び修正です。

## Chapter 1

### bitcoin-cliを使用している箇所で`-testnet`が抜けていてtestnetに接続できない。  
書籍ではP11のbitcoin.confに`testnet=3`を指定しているため、明示的に`-testnet`を指定しなくても、testnetに繋がるようになっています。もし`-testnet`を付与しないとうまくいかない場合は、bitcoin.confの設定を確認してみてください。