# 《誰是臥底》版本紀錄

本文件依遊戲版本由新到舊排列。早期程式曾先使用 v1.0.x 版號，後來重新從 v0.0.1 編號，因此早期 v1.0.x 保留在最後。現行規則見 [SPEC.md](SPEC.md)。

- **日期**為對應 GitHub 提交日期，採台灣時間 UTC+8。查無 GitHub Release 或標籤可核對正式發行日，因此各列以「提交日期」標示。首次上線或部署日期未確認。
- **已驗收**須有明確驗收紀錄，目前查無可據以標記「已驗收」的遊戲版本。v0.1.18 有使用者確認的規則基準，程式驗收另計。
- **待驗收**適用於目前版本已存在的程式行為。**開發中**集中於 Unreleased。歷史版本以「驗收未確認」標示，曾回退的試作會附註。相同版號曾對應不同程式快照時，使用提交連結區別。

## Unreleased

狀態為開發中／待安排，尚未有確認的下一個遊戲版號或發行日。

### Added

- AI 動態題庫接入現行遊戲。儲存庫保留早期 Worker 與設定說明。目前遊戲仍使用內建靜態題庫，接入和部署尚未完成。

### Fixed

- 尚無可確認的未發行修正。反猜與結算的重複送出、同名玩家結果高亮等項目仍在待驗證範圍，見 [SPEC.md](SPEC.md#6-實作狀態與驗收項目)。

## v0.1.x

| 版本 | 提交日期 | 類別 | 重要異動與狀態 | 提交 |
| --- | --- | --- | --- | --- |
| v0.1.20 | 2026-11-17 | Fixed | 加入首頁入口直接執行的備援，後續已回退。 | [`0a6fc27d`](https://github.com/lazygecko0717/undercover-game/commit/0a6fc27d58463ce8968b1e7a0238cd55e7af1fc8) |
| v0.1.19 | 2026-12-03 | Fixed | 成人詞組簡化後若兩側同詞，保留原詞組。兒童 300、成人 400、共用 100 已核對。此為目前 main 的遊戲版本，完整實機流程待驗收。 | [`4385f8b9`](https://github.com/lazygecko0717/undercover-game/commit/4385f8b9c91537dcd171d88d8f3ae1845364ad8f) |
| v0.1.19 | 2026-11-17 | Fixed | 同版號的較早快照曾修首頁「進入遊戲」互動，隨後回退。此筆為歷史快照。 | [`6351b07c`](https://github.com/lazygecko0717/undercover-game/commit/6351b07cffbc669541d6016d9102f56fd11351bf) |
| v0.1.18 | 2026-11-18 | Changed | 成人題庫詞語簡化、總數擴充至 400，含 100 題與兒童共用。此提交為後來採用的 v0.1.18 快照，使用者確認其為規則基準，未見完整程式驗收。 | [`75163f87`](https://github.com/lazygecko0717/undercover-game/commit/75163f87649bbbfade4b47002298fdf5f7195098) |
| v0.1.18 | 2026-11-17 | Changed | 同版號較早快照先行縮短成人題庫詞語，後來由 75163f87 對應的快照接續。 | [`b10a7429`](https://github.com/lazygecko0717/undercover-game/commit/b10a7429b0788514beaf854b87fe14df7b695130) |
| v0.1.17 | 2026-11-17 | Changed | 重新整理並驗證兒童與成人題庫的相近詞組，後續曾依要求復原至此版本。 | [`54c78575`](https://github.com/lazygecko0717/undercover-game/commit/54c7857530b1d26662e96db147d05e9c30c8652c) |
| v0.1.16 | 2026-11-17 | Changed | 重建兒童與成人相似詞配對。 | [`01248116`](https://github.com/lazygecko0717/undercover-game/commit/01248116762916afe0fcc4ab86f7b25fd52ee1a3) |
| v0.1.15 | 2026-11-17 | Fixed | 投票選中對象的外框、光暈與名稱改為綠色，修正畫面出現藍色。 | [`16dfa0b1`](https://github.com/lazygecko0717/undercover-game/commit/16dfa0b1624b7121b269b5f25bc2bff2024278cb) |
| v0.1.14 | 2026-11-17 | Changed | 調整投票選中及結果得分高亮，結果依臥底隊紅色、平民隊藍色區分。 | [`f88a8fbb`](https://github.com/lazygecko0717/undercover-game/commit/f88a8fbbdcd109e00ee4136035e0bf8502b6083e) |
| v0.1.13 | 2026-11-17 | Changed | 頭像選擇預設收合，點選更換時才展開。 | [`2750e960`](https://github.com/lazygecko0717/undercover-game/commit/2750e960a676b4b26bda9a29eaa83e449eba1dc3) |
| v0.1.12 | 2026-11-17 | Fixed | 禁止玩家重複選用頭像。 | [`b9542e41`](https://github.com/lazygecko0717/undercover-game/commit/b9542e416e730883b7109a76736fc06b2a58542f) |
| v0.1.11 | 2026-11-17 | Added | 新增 9 個頭像，可選頭像擴充至 18 個。 | [`35d81a2e`](https://github.com/lazygecko0717/undercover-game/commit/35d81a2eeaef6c4afbda9e33c18952770b103e5a) |
| v0.1.10 | 2026-11-17 | Removed | 取消兒童秘密卡片的詞語插圖提示。 | [`7ba40a9b`](https://github.com/lazygecko0717/undercover-game/commit/7ba40a9bf2c3a6f64bb8940215da9ac89b5a1575) |
| v0.1.9 | 2026-11-17 | Changed、Added | 獨立成人題庫，當時加入兒童詞語圖示，圖示於 v0.1.10 移除。 | [`b60b939e`](https://github.com/lazygecko0717/undercover-game/commit/b60b939ef5965e4bdf0699071381cda8bade23ba) |
| v0.1.8 | 2026-11-17 | Changed | 當時調整為兒童 300 題、成人 600 題。 | [`79d5e9b0`](https://github.com/lazygecko0717/undercover-game/commit/79d5e9b0bc252c9e8b9fa160cfc7c2278c62bf44) |
| v0.1.7 | 2026-11-17 | Changed | 當時擴充至兒童 500 題、成人 1000 題。 | [`6916bb5d`](https://github.com/lazygecko0717/undercover-game/commit/6916bb5d82e41abd2a60cde6980f69936865eab3) |
| v0.1.6 | 2026-11-17 | Changed | 統一各遊戲階段背景。 | [`18ca12b0`](https://github.com/lazygecko0717/undercover-game/commit/18ca12b0435fead674d804ab6e43bbcaa0e1648b) |
| v0.1.5 | 2026-11-17 | Changed | 更新開票中央資訊標籤。 | [`8d03302b`](https://github.com/lazygecko0717/undercover-game/commit/8d03302b6a1ea3de6242a520453939893514ecb8) |
| v0.1.4 | 2026-11-17 | Changed | 統一開票中央資訊字級，結果標題依勝方陣營著色。 | [`02bb65ca`](https://github.com/lazygecko0717/undercover-game/commit/02bb65caade5492ebacca3209b7465ab68293561) |
| v0.1.3 | 2026-11-17 | Changed | 調整開票文字及翻牌卡背，改為順時針發牌。 | [`3fbaafdb`](https://github.com/lazygecko0717/undercover-game/commit/3fbaafdbc6544b75aa35a3f65c2939fb9c60430d) |
| v0.1.2 | 2026-11-17 | Changed | 開票中央隱藏類別，放大開票文字。 | [`3d8b92d7`](https://github.com/lazygecko0717/undercover-game/commit/3d8b92d71fa35f908faa3c6f7a8927d3cde35096) |
| v0.1.1 | 2026-11-17 | Fixed | 修正反猜介面遮住玩家頭像。 | [`4d62ab6a`](https://github.com/lazygecko0717/undercover-game/commit/4d62ab6a783ab83cb1c6506afb5466b63ade39dd) |
| v0.1.0 | 2026-11-17 | Changed | 在復原 v0.0.96 程式後調整版本標記。 | [`3441fb5c`](https://github.com/lazygecko0717/undercover-game/commit/3441fb5c066253923c4963ee0480688863a2a7cd) |

## v0.0.x

以下是歷史開發版本，驗收結果未確認。部分當時的做法已由後續版本取代。

| 版本 | 提交日期 | 類別 | 重要異動 | 提交 |
| --- | --- | --- | --- | --- |
| v0.0.98 | 2026-11-17 | Removed、Added | AI 出題原型當時移除靜態題庫，另為 Worker 加入選用的每 IP 速率限制。本階段後續回退。 | [`9ec21905`](https://github.com/lazygecko0717/undercover-game/commit/9ec2190567f331a1ce7f7c551b9ddb198d72cb4b) |
| v0.0.97 | 2026-11-17 | Added | 原型整合 AI 動態題目，新增部署及設定說明。本階段後續回退。 | [`17d9ca7c`](https://github.com/lazygecko0717/undercover-game/commit/17d9ca7cd25b2807d5d159e0d5eec755b64e8f02) |
| v0.0.96 | 2026-11-17 | Fixed、Added | 修正結果頁得分玩家高亮。同版號的後續提交新增 Cloudflare Worker 範例。 | [`c8189cd2`](https://github.com/lazygecko0717/undercover-game/commit/c8189cd2e6b15143d6bf2c5aa2a19aa7f5a47014) |
| v0.0.95 | 2026-11-17 | Changed | 結果畫面改用玩家頭像，凸顯得分玩家。 | [`c7bec49e`](https://github.com/lazygecko0717/undercover-game/commit/c7bec49e50d16536c10b2b19ec192aa5e104b3ad) |
| v0.0.94 | 2026-11-17 | Added | 開票時高亮最高票玩家。 | [`41a2226c`](https://github.com/lazygecko0717/undercover-game/commit/41a2226c70798cd9f29d4f9f9651b9fba949e463) |
| v0.0.93 | 2026-11-17 | Removed | 移除投票頭像的選中縮放動畫。 | [`551ae9f1`](https://github.com/lazygecko0717/undercover-game/commit/551ae9f1723c44e5026fb4528cce06de28c6ba79) |
| v0.0.92 | 2026-11-17 | Changed | 投票直接點選玩家頭像。 | [`7071f24e`](https://github.com/lazygecko0717/undercover-game/commit/7071f24e3fc21c56788ff25bb9bfe9f38e485bf2) |
| v0.0.91 | 2026-11-17 | Changed | 調整頭像投票選擇、放大及名稱層次。 | [`13e6fd1d`](https://github.com/lazygecko0717/undercover-game/commit/13e6fd1d47f52d133aaa60170772cd85c402194c) |
| v0.0.90 | 2026-11-16 | Fixed | 修正當前投票者名稱在頭像下方的位置。 | [`af77440f`](https://github.com/lazygecko0717/undercover-game/commit/af77440f2f72bd5b0e01965c269d98189e32b732) |
| v0.0.89 | 2026-11-16 | Changed | 將當前投票者姓名置於頭像下方。 | [`9ddd0dad`](https://github.com/lazygecko0717/undercover-game/commit/9ddd0dad478b17142838661ceab83698503acd40) |
| v0.0.88 | 2026-11-16 | Changed | 放大玩家頭像顯示。 | [`0672ba6c`](https://github.com/lazygecko0717/undercover-game/commit/0672ba6c5f4c5d9aa33c2c3172a13c2b8a84f575) |
| v0.0.87 | 2026-11-16 | Added | 新增可選玩家頭像並修正版本標記。 | [`9d7a6dfa`](https://github.com/lazygecko0717/undercover-game/commit/9d7a6dfa1811ae02b0b0ce6e5f1e7ec199e05e56) |
| v0.0.86 | 2026-11-16 | Changed | 整理反猜接受的同義詞清單。 | [`2ae662dd`](https://github.com/lazygecko0717/undercover-game/commit/2ae662dd17409ede0fe2f468ddb767c5376266f8) |
| v0.0.85 | 2026-11-16 | Added | 反猜改用文字輸入，支援內建同義詞比對。 | [`5252af71`](https://github.com/lazygecko0717/undercover-game/commit/5252af71928c0171b42feaf0e2b46c20283912f9) |
| v0.0.84 | 2026-11-16 | Changed | 兒童及成人題庫可隨機交換平民詞與臥底詞。 | [`758c9480`](https://github.com/lazygecko0717/undercover-game/commit/758c9480acf12dd9124d56fdba33385e1ca0e64a) |
| v0.0.83 | 2026-11-16 | Added | 後續討論輪顯示已淘汰狀態。 | [`2c6ba0f8`](https://github.com/lazygecko0717/undercover-game/commit/2c6ba0f81f6aa8326060de7c2c42b772b7f747b8) |
| v0.0.82 | 2026-11-16 | Changed | 更新遊戲規則說明。 | [`ebc04f01`](https://github.com/lazygecko0717/undercover-game/commit/ebc04f01ce004c4566b60144b7f3c0188bf82214) |
| v0.0.81 | 2026-11-16 | Changed | 獲勝陣營全員獲得積分。 | [`b241dc81`](https://github.com/lazygecko0717/undercover-game/commit/b241dc81ebfc7d63eb5b9dd3b03abc7fcb4b6aea) |
| v0.0.80 | 2026-11-16 | Added、Changed | 加入討論計時，統一結果階段玩家位置。 | [`163cd078`](https://github.com/lazygecko0717/undercover-game/commit/163cd078ab669612d7fb7dfe2ef87539170f8bfd) |
| v0.0.79 | 2026-11-16 | Fixed | 修正臥底猜詞後無法切換階段。 | [`ca4e243e`](https://github.com/lazygecko0717/undercover-game/commit/ca4e243e7af0efab6e0700e4cf9564661d3d5e26) |
| v0.0.78 | 2026-11-16 | Changed | 本局結果顯示白板陣營。 | [`03fdffd4`](https://github.com/lazygecko0717/undercover-game/commit/03fdffd466a97c226441c5c6b4406313f23a73c8) |
| v0.0.77 | 2026-11-16 | Changed、Removed | 結果玩家顯示陣營，移除重複臥底資訊區。 | [`ce2dfe49`](https://github.com/lazygecko0717/undercover-game/commit/ce2dfe49e9bc67af3c673cf6e3290a2f3fe524b5) |
| v0.0.76 | 2026-11-16 | Changed | 調整投票玩家名稱與本局結果顯示。 | [`e0b6a938`](https://github.com/lazygecko0717/undercover-game/commit/e0b6a938b0f1a28821e12aeec85259871390d25e) |
| v0.0.75 | 2026-11-16 | Changed | 統一已翻牌及未翻牌玩家姓名字級。 | [`f78089e7`](https://github.com/lazygecko0717/undercover-game/commit/f78089e79b10de1a808ac16aa59f06b99d3eddfd) |
| v0.0.74 | 2026-11-16 | Changed | 調整中央資訊與玩家姓名字級。 | [`6d5ed3aa`](https://github.com/lazygecko0717/undercover-game/commit/6d5ed3aadd402ff9386d39e144ebf85a58e250e8) |
| v0.0.73 | 2026-11-15 | Changed | 簡化中央資訊，移除內框。 | [`eeae78cf`](https://github.com/lazygecko0717/undercover-game/commit/eeae78cfac801c383d88d58dcbec0dc1df4c4e1b) |
| v0.0.72 | 2026-11-15 | Changed | 調整中央四行資訊。 | [`650ab9c4`](https://github.com/lazygecko0717/undercover-game/commit/650ab9c4925ad04cb94c0ce94ccc482a95650de0) |
| v0.0.71 | 2026-11-15 | Changed | 發牌動畫完成後顯示局數和類別。 | [`a6ee6f7a`](https://github.com/lazygecko0717/undercover-game/commit/a6ee6f7a7af9f0515a8cd887173fc3ec310836e9) |
| v0.0.70 | 2026-11-15 | Removed | 當時從結果區移除局數和詞語類型資訊。 | [`16e6f408`](https://github.com/lazygecko0717/undercover-game/commit/16e6f408b7ef09be096f339b2764f53027dd3d51) |
| v0.0.69 | 2026-11-15 | Changed | 放大討論計時文字。 | [`7ce75bf7`](https://github.com/lazygecko0717/undercover-game/commit/7ce75bf728059998650aeacc14116c0e729daab2) |
| v0.0.68 | 2026-11-15 | Changed | 當時結果只顯示得分者，並放大投票名稱。 | [`b38de46c`](https://github.com/lazygecko0717/undercover-game/commit/b38de46c9095c8b84ff5037f8e644c64058a0bdd) |
| v0.0.67 | 2026-11-15 | Changed | 放大局數及類別提示文字。 | [`44821d72`](https://github.com/lazygecko0717/undercover-game/commit/44821d72cfd3b9098bec02d67681b85a1f54dff4) |
| v0.0.66 | 2026-11-15 | Removed | 移除類別提示前綴。 | [`bff1e8fb`](https://github.com/lazygecko0717/undercover-game/commit/bff1e8fbd0f09944064a4054dcf05fcd23dbba14) |
| v0.0.65 | 2026-11-15 | Changed | 局數與題目類別移至玩家區中央。 | [`c01369a3`](https://github.com/lazygecko0717/undercover-game/commit/c01369a3d360aa872290b53c8d471f2c724f92a0) |
| v0.0.64 | 2026-11-15 | Fixed | 修正確認淘汰按鈕的階段切換。 | [`1b18faae`](https://github.com/lazygecko0717/undercover-game/commit/1b18faae76314adea7b95be111e25871cc17d9c3) |
| v0.0.63 | 2026-11-15 | Changed | 結果圓圈沿用前階段位置，身份詞語移到中央。 | [`d8bf2142`](https://github.com/lazygecko0717/undercover-game/commit/d8bf21426089e8b6097f8b47c31e59ef0fab2740) |
| v0.0.62 | 2026-11-15 | Added、Removed | 結果加入玩家狀態圓圈，移除重複標題。 | [`33436c2c`](https://github.com/lazygecko0717/undercover-game/commit/33436c2c4d5a42d3bbd4593351a9ff8a8cfb5e09) |
| v0.0.61 | 2026-11-15 | Changed | 放大當前翻牌玩家名稱。 | [`749fadb1`](https://github.com/lazygecko0717/undercover-game/commit/749fadb15ccb7b02e1a3212a5fd945605f59dbaa) |
| v0.0.60 | 2026-11-15 | Changed | 結果階段標題顯示獲勝隊伍。 | [`ea4010c2`](https://github.com/lazygecko0717/undercover-game/commit/ea4010c27126625007f3e3fbe37538dace5efc53) |
| v0.0.59 | 2026-11-15 | Changed | 當時將兒童題庫擴充至 200 組。 | [`fe331d21`](https://github.com/lazygecko0717/undercover-game/commit/fe331d2118b4f581c82dce7b8a02479904be370a) |
| v0.0.58 | 2026-11-14 | Changed | 階段說明預留三行空間。 | [`214c9fbe`](https://github.com/lazygecko0717/undercover-game/commit/214c9fbed51dece38b263619dadba918243e4be8) |
| v0.0.57 | 2026-11-14 | Changed | 調整臥底勝利條件說明文字。 | [`839d3334`](https://github.com/lazygecko0717/undercover-game/commit/839d3334981079c82ac879fdb5a1a430c4765b79) |
| v0.0.56 | 2026-11-14 | Changed、Removed | 將得分補入階段說明，移除大型勝方標題。 | [`7b3f0983`](https://github.com/lazygecko0717/undercover-game/commit/7b3f09834853fd15382135140ef5f8539d75168b) |
| v0.0.55 | 2026-11-14 | Fixed、Changed | 更新結果說明及臥底反敗為勝計分。 | [`e8138b7d`](https://github.com/lazygecko0717/undercover-game/commit/e8138b7df404d2caec507c71d70c93b55e126910) |
| v0.0.54 | 2026-11-14 | Changed | 統一中央牌堆及玩家卡片的卡背。 | [`f150fbb7`](https://github.com/lazygecko0717/undercover-game/commit/f150fbb77e6ea7c007a169f60c0eab73a58ff374) |
| v0.0.53 | 2026-11-14 | Fixed | 每次重新發牌均播放發牌動畫。 | [`cdd1ab07`](https://github.com/lazygecko0717/undercover-game/commit/cdd1ab07b4212f1cb9185d0f03ec2fb7a33dc63e) |
| v0.0.52 | 2026-11-14 | Fixed | 發牌動畫完成後維持座位卡片可見。 | [`289ca034`](https://github.com/lazygecko0717/undercover-game/commit/289ca034cbe0244cdf2dc7fc34aa44fd114f205b) |
| v0.0.51 | 2026-11-14 | Changed | 放慢發牌速度，放大最下方玩家牌圖。 | [`74579a0b`](https://github.com/lazygecko0717/undercover-game/commit/74579a0b083a6a464ec2e7eeadf5f34e19484fec) |
| v0.0.50 | 2026-11-14 | Fixed | 避免發牌動畫完成後卡片再次移動。 | [`70230975`](https://github.com/lazygecko0717/undercover-game/commit/7023097551b7c54f9d55c93d5134153789134e27) |
| v0.0.49 | 2026-11-14 | Fixed | 調整動畫期間座位與中央發牌的顯示。 | [`45cce47d`](https://github.com/lazygecko0717/undercover-game/commit/45cce47d9076687169ad90107162ce7b6a1b1bc6) |
| v0.0.48 | 2026-11-13 | Fixed | 修正查看累積分數後返回原階段。 | [`0d9176ba`](https://github.com/lazygecko0717/undercover-game/commit/0d9176ba721c96aaa11fd51fdf4c8a06278ec709) |
| v0.0.47 | 2026-11-13 | Added | 累積分數頁返回原本的遊戲階段。 | [`4266c7a9`](https://github.com/lazygecko0717/undercover-game/commit/4266c7a91fc5a2ce4d47600a5a8823b774ec1cdc) |
| v0.0.46 | 2026-11-13 | Added | 本局結果加入訊息欄。 | [`d52a784f`](https://github.com/lazygecko0717/undercover-game/commit/d52a784fb861247f4fd57a2b9bc3b0d8a7a113f4) |
| v0.0.45 | 2026-11-13 | Changed | 各階段標題預留兩行。 | [`ce91f99a`](https://github.com/lazygecko0717/undercover-game/commit/ce91f99a405d3658b4d122d7805acc0e2b231915) |
| v0.0.44 | 2026-11-13 | Changed | 調整公開討論標題。 | [`f40d63b1`](https://github.com/lazygecko0717/undercover-game/commit/f40d63b1fea28e0580372a017697e23e5ea8175e) |
| v0.0.43 | 2026-11-13 | Changed | 調整秘密投票文字。 | [`72fd45a6`](https://github.com/lazygecko0717/undercover-game/commit/72fd45a6e2048482e2c2255bed5b1920fc31b564) |
| v0.0.42 | 2026-11-13 | Changed | 調整討論操作說明。 | [`f602c923`](https://github.com/lazygecko0717/undercover-game/commit/f602c923e8c84c35ac26c80ff24382c861377fcd) |
| v0.0.41 | 2026-11-13 | Changed | 更新討論階段文字。 | [`ec25686c`](https://github.com/lazygecko0717/undercover-game/commit/ec25686c86371eb87ec6d965d6281faa2f6c280d) |
| v0.0.40 | 2026-11-13 | Changed | 更新秘密發牌階段文字。 | [`8f98a95e`](https://github.com/lazygecko0717/undercover-game/commit/8f98a95eab68e466709bb942f233ffc5711323d4) |
| v0.0.39 | 2026-11-13 | Changed | 顯示當前投票者姓名並更新發牌標題。 | [`7b797cf8`](https://github.com/lazygecko0717/undercover-game/commit/7b797cf80a0da1ec9f229d680ed5ac34762ccdcf) |
| v0.0.38 | 2026-11-13 | Changed | 玩家大小與座位位移一同動畫化。 | [`b7aa4211`](https://github.com/lazygecko0717/undercover-game/commit/b7aa4211474e7b3f4a312e81b50590bbf43612a9) |
| v0.0.37 | 2026-11-13 | Changed | 調整發牌卡片比例及轉場。 | [`949ddd60`](https://github.com/lazygecko0717/undercover-game/commit/949ddd60798e8343ab7aaa784b9787f95cac523e) |
| v0.0.36 | 2026-11-13 | Changed | 區分當前與非當前玩家卡片尺寸。 | [`19ed638a`](https://github.com/lazygecko0717/undercover-game/commit/19ed638a5cdb73125d23d8ba3236c039b7100823) |
| v0.0.35 | 2026-11-13 | Fixed | 變更人數時不自動開啟姓名設定。 | [`3cc64487`](https://github.com/lazygecko0717/undercover-game/commit/3cc644874c9052dec22ed315882191ef3f9bc355) |
| v0.0.34 | 2026-11-13 | Changed | 放大局數資訊。 | [`69c5237b`](https://github.com/lazygecko0717/undercover-game/commit/69c5237b6fbdc8cba3ffb8d5e96c5faf81e9ec9b) |
| v0.0.33 | 2026-11-13 | Changed | 將局數及類別移至玩家圓圈上方。 | [`feefa9a9`](https://github.com/lazygecko0717/undercover-game/commit/feefa9a9035287912442d7e9fc8e967e6884748a) |
| v0.0.32 | 2026-11-13 | Changed | 以發牌畫面統一各階段版面。 | [`7286d933`](https://github.com/lazygecko0717/undercover-game/commit/7286d933443aad777233e3bfc4087b03fcf15099) |
| v0.0.31 | 2026-11-13 | Changed | 更新秘密投票階段文字。 | [`12dec1a2`](https://github.com/lazygecko0717/undercover-game/commit/12dec1a24f738aea468b32a42af329bffc16785b) |
| v0.0.30 | 2026-11-13 | Changed | 更新秘密翻牌階段文字。 | [`7e02b202`](https://github.com/lazygecko0717/undercover-game/commit/7e02b202e5c226b2cac39aed92d98efd0c669ef5) |
| v0.0.29 | 2026-11-13 | Changed | 發牌提示依當前狀態更新。 | [`2eac1450`](https://github.com/lazygecko0717/undercover-game/commit/2eac14504704b79d8d4f95ca2c0772b3e4334e33) |
| v0.0.28 | 2026-11-13 | Removed | 當時隱藏當前投票者標記與姓名。 | [`9a14154f`](https://github.com/lazygecko0717/undercover-game/commit/9a14154f909bfd1b742a69d9cd2229ef23814c0d) |
| v0.0.27 | 2026-11-13 | Changed | 更新階段標題。 | [`68e34513`](https://github.com/lazygecko0717/undercover-game/commit/68e345137cf2d359631d8f93412ac7af05097927) |
| v0.0.26 | 2026-11-13 | Fixed | 修正平票重投訊息欄錯誤。 | [`8b93dded`](https://github.com/lazygecko0717/undercover-game/commit/8b93dded4dccbc70369e634da653059f45396689) |
| v0.0.25 | 2026-11-12 | Changed | 調整討論、投票訊息欄與滿版布局。 | [`248e750a`](https://github.com/lazygecko0717/undercover-game/commit/248e750ae85e939686d4bb89d66d14695eca42dc) |
| v0.0.24 | 2026-11-12 | Changed | 調整最後翻牌的座位旋轉及討論訊息欄。 | [`c831bc93`](https://github.com/lazygecko0717/undercover-game/commit/c831bc93cbe2ef7e00cee93bc52329a4dad42a9a) |
| v0.0.23 | 2026-11-12 | Changed | 討論階段保留玩家圓圈。 | [`945af569`](https://github.com/lazygecko0717/undercover-game/commit/945af569b620e2993860b420f512f7f177f65cf1) |
| v0.0.22 | 2026-11-12 | Changed | 調整翻牌訊息欄與響應式全螢幕版面。 | [`1373f73c`](https://github.com/lazygecko0717/undercover-game/commit/1373f73c6b4f8a7dffa63dba379a40682737b2ba) |
| v0.0.21 | 2026-11-12 | Changed | 將 v0.0.15 程式快照恢復為 v0.0.21。 | [`90dc81ee`](https://github.com/lazygecko0717/undercover-game/commit/90dc81eeecb5526124081d8b259f364f1f778923) |
| v0.0.20 | 2026-11-12 | Changed | 恢復各遊戲區域標題。 | [`fc971fb0`](https://github.com/lazygecko0717/undercover-game/commit/fc971fb04e913bdd418d9bd32f64a4f862e8eca8) |
| v0.0.19 | 2026-11-12 | Changed | 設定頁改為響應式全螢幕。 | [`9a3959b2`](https://github.com/lazygecko0717/undercover-game/commit/9a3959b2b3bd9bb28f60d5513b528d7afaef76bd) |
| v0.0.18 | 2026-11-12 | Changed | 調整設定畫面高度，後續曾依要求復原至此版本。 | [`9d115ff3`](https://github.com/lazygecko0717/undercover-game/commit/9d115ff38c81c96a702f93cbce86eb57587ec327) |
| v0.0.17 | 2026-11-12 | Changed、Removed | 翻牌說明及類別移至訊息欄，移除區域標題。 | [`82dbf344`](https://github.com/lazygecko0717/undercover-game/commit/82dbf344c888d47ac69eead2c0e320d450441a17) |
| v0.0.16 | 2026-11-12 | Added | 新增訊息、玩家狀態及決策區的框架。 | [`93b713e6`](https://github.com/lazygecko0717/undercover-game/commit/93b713e6bfca13c893c72d7d9bce5971c9270cff) |
| v0.0.15 | 2026-11-12 | Changed | 調整放大鏡框線顏色及粗細。 | [`2b0c8775`](https://github.com/lazygecko0717/undercover-game/commit/2b0c8775dd36e196561d95c6094215b1f45d7d3c) |
| v0.0.14 | 2026-11-12 | Removed | 移除秘密卡提示與放大鏡橘色外框。 | [`455694fa`](https://github.com/lazygecko0717/undercover-game/commit/455694fa909c2503d4c82d00188242775c46cd06) |
| v0.0.13 | 2026-11-12 | Added | 設定頁加入規則說明視窗。 | [`5cb7df8b`](https://github.com/lazygecko0717/undercover-game/commit/5cb7df8b9c2846290945c2c81b5a5154393c9dd4) |
| v0.0.12 | 2026-11-12 | Changed、Removed | 設定頁適應視窗尺寸並移除額外提示。 | [`84c89b83`](https://github.com/lazygecko0717/undercover-game/commit/84c89b83e144d2eeb9069d51dbe328d0e775edde) |
| v0.0.11 | 2026-11-11 | Changed | 卡背加入放大鏡圖案並更新卡面邊框。 | [`274c25fd`](https://github.com/lazygecko0717/undercover-game/commit/274c25fde555a4f7b9952d802240cf7948d7b43e) |
| v0.0.10 | 2026-11-11 | Changed | 首頁及遊戲標頭使用上傳的人物 PNG。 | [`06f3089c`](https://github.com/lazygecko0717/undercover-game/commit/06f3089c30867cc63d0536ba5f39eff4bdae6e4f) |
| v0.0.9 | 2026-11-11 | Changed | 統一首頁神祕人物為新兜帽素材。 | [`2902d7ff`](https://github.com/lazygecko0717/undercover-game/commit/2902d7ff0cb5011a256f082c9edc4e29a6bcdca7) |
| v0.0.8 | 2026-11-11 | Changed | 調整神祕人物為陰影兜帽造型。 | [`563d9226`](https://github.com/lazygecko0717/undercover-game/commit/563d9226e9f9ca9940e67914e3991240559bac26) |
| v0.0.7 | 2026-11-11 | Changed | 調整神祕人物風格。 | [`9711d89f`](https://github.com/lazygecko0717/undercover-game/commit/9711d89fbfc06da556ff936382be692f221e767f) |
| v0.0.6 | 2026-11-11 | Added | 選單旁新增神祕人物動畫。 | [`0bff6f00`](https://github.com/lazygecko0717/undercover-game/commit/0bff6f0058afe2a1c3fedbdd997fe12d6cc01d52) |
| v0.0.5 | 2026-11-11 | Changed | 將遊戲操作集中至圖示下拉選單。 | [`87eb7f56`](https://github.com/lazygecko0717/undercover-game/commit/87eb7f567f5562861b0cf8b7980b800c142ebd1e) |
| v0.0.4 | 2026-11-11 | Added | 加入主畫面按鈕與平台操作指引。 | [`90ce2dd7`](https://github.com/lazygecko0717/undercover-game/commit/90ce2dd75d2386a0dc41e9f074a4edad1bc0a3dd) |
| v0.0.3 | 2026-11-11 | Added | 玩家交接時座位位置動畫。 | [`cc71de4a`](https://github.com/lazygecko0717/undercover-game/commit/cc71de4a868d0514da1b0c10080614c94e39aeb3) |
| v0.0.2 | 2026-11-11 | Fixed | 修正已翻牌標記隨玩家座位更新。 | [`92fcdd22`](https://github.com/lazygecko0717/undercover-game/commit/92fcdd22316531ac64ce377010b8929153ffedfa) |
| v0.0.1 | 2026-11-11 | Changed | 將首頁版本標記改為 v0.0.1 並開始後續 v0.x 序列。 | [`8af4cc35`](https://github.com/lazygecko0717/undercover-game/commit/8af4cc35150f1ffb8b46fa504a0903a24fd2632f) |

## 早期 v1.0.x

這兩個首頁版號早於 v0.0.1，驗收結果未確認。

| 版本 | 提交日期 | 類別 | 重要異動 | 提交 |
| --- | --- | --- | --- | --- |
| v1.0.1 | 2026-11-11 | Changed | 秘密確認與投票時，讓當前玩家保持在最下方。 | [`65d367b6`](https://github.com/lazygecko0717/undercover-game/commit/65d367b6f5cb38a7c89fb8c4b960c20a0a7299c4) |
| v1.0.0 | 2026-11-11 | Changed | 更新首頁版本標記和音樂，同版號後續提交調整背景音樂及按鈕音量。 | [`db784650`](https://github.com/lazygecko0717/undercover-game/commit/db7846507c238f823b4592a46cc4a26f3c4df6c2) |

## 未能對應版本的早期提交

早期已有白板角色、陣營勝負規則、臥底反猜、秘密投票與平票處理、討論計時及累積排行榜。提交紀錄可確認這些功能何時進入儲存庫，但它們當時的發行版號未確認。現行玩法以 [SPEC.md](SPEC.md) 為準。
