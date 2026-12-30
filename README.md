# 實驗室網站模板（繁體中文化）

原始模板： [ricelectric/laboratory-website](https://github.com/ricelectric/laboratory-website)

本版本翻譯為繁體中文，並整理欄位的待填提示。保留原作者的黑白版面與 MIT LICENSE。
實際資訊均需自行填寫。

## 如何修改

在任一 HTML 檔案中搜尋「待填」，即可找到需要替換的資料。修改標題、頁尾及 LOGO 時，
請同步更新六個 HTML 檔案的共用內容。

- index.html：首頁、實驗室簡介、三則近期消息。
- about.html：研究方向、各研究主題及研究成果圖片。
- research.html：研究計畫、專案、論文發表與研究成果。
- news.html：最新消息與活動。日期使用 YYYY/MM/DD，與首頁同步更新。
- members.html：教授、秘書、學生、歷屆成員與合作研究人員。依實際情況增加或刪除不需要的項目。
- access.html：地址、電話、Email、傳真及交通方式。將地圖佔位區替換為 Google Maps 嵌入的 iframe，保留 class="map"。
- images/：存放獲准公開的圖片。logo-placeholder.png 與 research-placeholder.png 是本版本新增的本機佔位圖。
- style.css：樣式（只更改繁中字型及待填地圖的樣式）。
- script.js：手機導覽選單（原檔不變）。

### 預覽與部署

開啟 index.html 可直接預覽。將解壓縮後根目錄內所有檔案與 images 資料夾，
上傳至自己的 GitHub Repository 根目錄（不要再包一層資料夾）。
Settings → Pages → Deploy from a branch → main → /(root) → Save。

請保留 LICENSE 原作者授權聲明。資料填寫完成後，再確認公開授權、連結、日期與個人資料正確性。

---

## 原始模板說明與示意截圖

# laboratory-website

This is a simple and flexible template for a laboratory website. More information is available [here](https://qiita.com/ricelectric/items/183405882b78f4297227).

![index.png](https://github.com/ricelectric/laboratory-website/blob/main/images/index.png)
![about.png](https://github.com/ricelectric/laboratory-website/blob/main/images/about.png)
![research.png](https://github.com/ricelectric/laboratory-website/blob/main/images/research.png)
![news.png](https://github.com/ricelectric/laboratory-website/blob/main/images/news.png)
![members.png](https://github.com/ricelectric/laboratory-website/blob/main/images/members.png)
![access.png](https://github.com/ricelectric/laboratory-website/blob/main/images/access.png)
