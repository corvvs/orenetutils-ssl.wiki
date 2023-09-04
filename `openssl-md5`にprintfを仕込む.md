## 経緯

`openssl md5`の内部状態を見るために`printf`を仕込むのに死ぬほど苦労したのでメモっておく。

## 手順

1. 関数`md5_block_data_order`に必要な出力を仕込む
2. `md5_local.h`の冒頭の`define`群をコメントアウトする
    - `#  define md5_block_data_order ossl_md5_block_asm_data_order` ← これがあると, CではなくASMのコードが呼ばれてしまう
3. ビルドアントインストール `make clean && make && make install_sw`
4. 実行 `echo TEST | ./apps/openssl md5`
