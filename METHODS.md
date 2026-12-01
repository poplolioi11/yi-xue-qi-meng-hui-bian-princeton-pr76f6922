# 方法 · Methods

本版依館方 IIIF順序編號，涵蓋 12 冊、641 幅。每幅記館方頁面連結、分冊、書面及工作影像 SHA-256。原圖正文、附註、題名和版心依實際所見記錄。按十二冊裝訂次序，逐幅先右書面後左書面、逐面由右向左。版心、方序、正文、雙行小字、原圈點及可確定的後手朱筆分層。無字襯葉、單純透墨與疊葉不重錄為正文。

本機 NDLOCR 對全本 641 幅提取候選，其中 598 幅有可回查紀錄。公開轉錄以逐幅原圖判讀為準。逐幅評估正面印文、原刻句讀、眉批及疑難筆畫。透明紙、背頁透墨與相鄰頁露出處按所見註記。轉錄選用相符的 Unicode 字元，保留可表示的異體。

JSON 與 TSV 的 `after` 為同一欄的零起算 Unicode 碼點邊界，可記多個相鄰標記。TEI P5 以 `pb@facs` 對應影幅，以 `lb` 和 `seg` 記欄序，句讀採 `pc`，其他標記採 `note`。局部節略如有發生，TXT／JSON 在原位置標成「〔略錄〕」，TEI 以 `gap` 記錄。

發布前逐幅對照來源及影像雜湊，驗證 JSON、閱讀文字、原文錨位、TEI Relax NG 格式及 ZIP 所含檔案。此版是 AI 輔助影像覆核，尚待人工全文雙校與字錯率量測。

All 641 canvases were inspected against the source images with AI assistance. Local NDLOCR yielded candidate receipts for 598 of 641 attempted canvases. The release is anchored to the individually reviewed facsimile.The twelve bound volumes follow the digital facsimile order. Right and left faces, block labels, entry numbers, small notes, source circles and identifiable later marks are distinguished. Blank leaves and ink show-through are identified separately. Character anchors carry observed stops and marginal marks. Structural checks verify alignment between the files. No complete human collation or measured error rate is available.

[館方目錄](https://catalog.princeton.edu/catalog/9939240113506421) · [館方 IIIF 分冊總目](https://figgy.princeton.edu/concern/scanned_resources/045766c4-a87b-494e-963a-ac1289433055/manifest)
