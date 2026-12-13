# WN-DAX5400QR OpenWrt (NSS) build

I-O DATA WN-DAX5400QR 向け OpenWrt イメージを GitHub Actions でビルドするリポジトリ。

- 上流: [kuncy7/openwrt-nss-edma](https://github.com/kuncy7/openwrt-nss-edma)（Qualcomm NSS オフロード入り、ブランチ `c3po-tag-8021q`）
- ボード対応: musashino205 氏の WN-DAX5400QR 対応を移植したパッチ（`patches/wn-dax5400qr-board.patch`）
- 設定: `seed.config`（NSS 有効化、LuCI＋日本語）
- 週1回上流の更新を確認し、新しいリビジョンのときだけビルドしてリリースに添付する。同じ上流＋同じパッチ/設定では再ビルドしない（手動実行で force 指定時のみ再実行）

書き込みは自己責任。sysupgrade イメージを使うこと。
