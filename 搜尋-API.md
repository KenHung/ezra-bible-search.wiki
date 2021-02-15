搜尋後端內有兩個 endpoint:

# Search
```
GET /api/search?q=關鍵字[&book=搜尋範圍][&top=結果數目]
```
搜尋相關經文，結果以 JSON 格式顯示。  
參數：
* q - 搜尋關鍵字
* book (optional) - 搜尋範圍，目前支援以下範圍：
```
['nt', 'ot', 'gospels', 'letters', 'torah', 'history', 'poetry', 'prophecy']
(新約, 舊約, 四福音, 書信, 摩西五經, 歷史書, 詩歌/智慧書, 先知書)

['gen', 'ex', 'lev', 'num', 'deut', 'josh', 'judg', 'ruth', '1sam', '2sam', '1kin', '2kin', '1chr', '2chr', 'ezra', 'neh', 'esth', 'job', 'ps', 'prov', 'eccl', 'song', 'is', 'jer', 'lam', 'ezek', 'dan', 'hos', 'joel', 'amos', 'obad', 'jon', 'mic', 'nah', 'hab', 'zeph', 'hag', 'zech', 'mal', 'matt', 'mark', 'luke', 'john', 'acts', 'rom', '1cor', '2cor', 'gal', 'eph', 'phil', 'col', '1thess', '2thess', '1tim', '2tim', 'titus', 'philem', 'heb', 'james', '1pet', '2pet', '1john', '2john', '3john', 'jude', 'rev']
(聖經任何一卷)
```
* top (optional) - 顯示的結果數目，必需是 1 - 100

結果樣本：
```JavaScript
{
    status: "success",
    data: [{
        score: 2, // 總關聯度
        kw_scores: { "指摘": 1, "鄰舍": 1 }, // 每個詞彙的關聯度
        ref: { book: "lev", chap: 19, vers: 17 }, // 經文出處
        text: "「不可心裡恨你的弟兄；總要指摘你的鄰舍，免得因他擔罪。" // 和合本經文
    }, ...
    ]
}
```

# Related-Keywords
```
GET /api/related-keywords?q=關鍵字
```
搜尋聖經內和關鍵字近似的詞彙，目前顯示五組關聯度最高的關鍵字，結果以 JSON 格式顯示。  

結果樣本：
```JavaScript
{
    status: "success",
    data: [ "指摘 鄰居", "指摘 鄰里", "指摘 隔壁", "指摘 近鄰", "指責 鄰舍" ]
}
```