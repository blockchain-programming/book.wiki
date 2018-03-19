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
### P.13 getinfoの廃止

P.13でブロックチェーンの情報を確認するのに`getinfo` RPCを使用していますが、このRPCは非推奨となり削除されました。`getinfo`の代わりに`getblockchaininfo`を使用すると現在のブロックチェーンの情報を確認することができます。

```javascript
$ bitcoin-cli getblockchaininfo
{
  "chain": "test",
  "blocks": 1288545,
  "headers": 1288545,
  "bestblockhash": "000000003c368b3640f6b2b61691737b03bffe20336314da2a86de39cbf59cac",
  "difficulty": 1,
  "mediantime": 1521419195,
  "verificationprogress": 0.9999980398449392,
  "initialblockdownload": false,
  "chainwork": "000000000000000000000000000000000000000000000037e375549310746130",
  "size_on_disk": 12956981755,
  "pruned": false,
  "softforks": [
    {
      "id": "bip34",
      "version": 2,
      "reject": {
        "status": true
      }
    },
    {
      "id": "bip66",
      "version": 3,
      "reject": {
        "status": true
      }
    },
    {
      "id": "bip65",
      "version": 4,
      "reject": {
        "status": true
      }
    }
  ],
  "bip9_softforks": {
    "csv": {
      "status": "active",
      "startTime": 1456790400,
      "timeout": 1493596800,
      "since": 770112
    },
    "segwit": {
      "status": "active",
      "startTime": 1462060800,
      "timeout": 1493596800,
      "since": 834624
    }
  },
  "warnings": "Warning: unknown new rules activated (versionbit 28)"
}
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