コードのメモ

選択中のcellでenterをクリックすると編集可能になり、編集中にenterを押すと、編集終了になる。  
これは、 `isEdited` で管理している。

`input` タグに関してenterをクリックすると

1. @keyup.enter  
2. addEventListnerで登録したイベント 

の順で実行される。


