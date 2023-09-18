# Formatterについて
*Black*を使用します。  
## 導入方法(VSCode)
1. 拡張機能[BlackFormatter](https://marketplace.visualstudio.com/items?itemName=ms-python.black-formatter)をインストールします
1. 以下の設定を追加します
```
 "[python]": {
    "editor.defaultFormatter": "ms-python.black-formatter",
    "editor.formatOnSave": true
  },
```
1. 保存時に自動でフォーマットされるようになります
