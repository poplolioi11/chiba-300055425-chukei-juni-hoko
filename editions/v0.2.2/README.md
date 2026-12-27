# 《仲景十二法考》（權田直助，千葉大學附屬圖書館亥鼻分館，國書 300055425） / Chūkei jūnihō kō — Gonda Naosuke on Zhang Zhongjing's Twelve Methods

**0.2.2 補校**　[前版](https://doi.org/10.5281/zenodo.25692175)　[逐項紀錄](errata.json)

圖 10 左 14 欄夾註「若食入口即吐」的 PDF 文字層把「口」抽成「又」。已校正複製與搜尋映射，逐頁比對排版稿。逐欄正文、疑讀及原有六項補校均保留。

AI 定點核對，未經真人覆核。本版沿用 0.2.1 已訂正內容。[前版校記](ERRATA-v0.2.1.md)與本版分列。

This version retains the previous corrections. AI-assisted, without human verification. Corrects the PDF text layer for 口 in 010L14. No transcription change.


**0.2.1 定點補校**　[補校表](ERRATA-v0.2.1.md)　·　[逐項紀錄](errata-v0.2.1.json)　·　[前版](https://doi.org/10.5281/zenodo.25419493)

0.2.1 由 AI 參照原圖補校 6 處。前版裁定保留在原校訂紀錄，請併讀補校表。未經真人全文複核。

This release updates the locations listed in the errata after targeted AI image review. The previous review history is preserved. No human verification has been performed.

權田直助（1809–1887）的《仲景十二法考》從《傷寒論》與《金匱要略》的讀法談起，討論日本醫家如何把張仲景的治法分成十二類。卷首以漢字假名交書，後文將方名與小字注分欄排列，卷末另列附方。這份材料可用於研究漢籍在日本的閱讀史、醫學分類和表格編排。

全冊 23 幅均有圖源定位，提供逐欄及分項閱讀本，含 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。未經人工全文校訂。

In Chūkei jūnihō kō, the Japanese physician Gonda Naosuke (1809–1887) discusses the Shanghan lun and Jingui yaolüe and arranges Zhang Zhongjing’s methods into twelve categories. Japanese introductory prose gives way to tiered lists of formula names, small-print annotations and a supplement. The volume documents how medical classics were read, classified and laid out on the page in Japan.

The dataset maps all 23 frames to the scans, with a source transcription and reading edition in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. No full human collation.

**v0.2.2** · [本版下載](https://github.com/poplolioi11/chiba-300055425-chukei-juni-hoko/releases/tag/v0.2.2) · [系列 DOI](https://doi.org/10.5281/zenodo.25419139) · [書誌](https://kokusho.nijl.ac.jp/biblio/300055425) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055425/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300055425-chukei-juni-hoko)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

第 3 幅左面是題名、署名與序文。第 5 幅右上書眉另有細字，見 [原圖索引](frames.tsv) 的幅註。第 7 幅起為分項表，第 20 幅左面另起附方，PDF 將該幅左右兩面分頁。第 1、2、22、23 幅沒有原書正文。作者生平見[國學院大學](https://jmapps.ne.jp/kokugakuin/det.html?data_id=40179)。

〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字或訓點，｜分隔並行小字，從右讀起。序文接欄，表內分項，未增補現代句讀。 共 339 個文字單位。序文以實體直欄為單位，表內以題、方名和所附小注定位，遇同一直欄分列數項時拆記。例「008R01」是第八幅右面的第一項。先右面、後左面，各面按段由右至左。原書有些項目縱向相接或跨段，次序為編輯判讀。單位編號依該版而定。原字盡可能照錄，變體假名以可辨讀音轉寫，各版均非原字形複製。└ 代表注中的直角形記號。

The preface (frames 003–006) is indexed by physical column. From 007, each heading or entry has an identifier. R and L indicate the right and left faces. Within a face, the editorial sequence follows tiers from right to left. The supplement starts at 020 L. Marks 〖 〗 indicate uncertain readings and □ marks illegible text. Side notes are enclosed in 〔 〕 with ｜ between parallel parts.

- [small-text.tsv](small-text.tsv) 列 309 段小字及訓讀標記。start、end 以逐欄原字串 Unicode 碼位從零起算，含括號，終點不含。depth 1 為最外層，2 為其內的註記。欄內位置與讀序不推定為單字座標。

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 33 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 33 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the 4800-pixel image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](https://github.com/poplolioi11/chiba-300055425-chukei-juni-hoko/releases/tag/v0.1.0)

## Methods

<p>兩份 AI 讀稿獨立留存後，逐幅檢查異讀、行款、附注與空面，並記錄裁定。變體假名按所讀轉寫。雙行小注以分隔線保留順序，段次是編輯判讀。</p><p>Two isolated AI readings were retained and checked frame by frame, including annotations and blank faces. Variant kana are transcribed by reading. Small type is separated from the headwords. The sequence of entries reflects editorial judgment.</p>

## Notes

<p>「仲景十二法考」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 館藏號 81468。館目未標此本刊年，作者生卒年不作刊年。歷史文獻僅供研究。</p><p>Source DOI 10.20730/300055425, shelfmark 81468. The catalogue does not date this copy. No library images are distributed. This historical source is not clinical guidance.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《仲景十二法考》（權田直助，千葉大學附屬圖書館亥鼻分館，國書 300055425） / Chūkei jūnihō kō — Gonda Naosuke on Zhang Zhongjing's Twelve Methods*. v0.2.2. GitHub. https://github.com/poplolioi11/chiba-300055425-chukei-juni-hoko/releases/tag/v0.2.2

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300055425-chukei-juni-hoko/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
