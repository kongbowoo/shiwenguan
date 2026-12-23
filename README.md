# 诗文馆

面向中小学生的古诗词与古文学习网站。书库收录 **177 篇**，包括小学 114 篇、初中 34 篇和高中 29 篇。小学和初中按年级、册次编排，高中按诗、词、曲和古文编排。

**[打开诗文馆](https://shici-xiao-shuyuan.adroithill2.chatgpt.site)** · **[浏览书库](https://shici-xiao-shuyuan.adroithill2.chatgpt.site/#library)** · **[查看 GitHub 源码](https://github.com/kongbowoo/shiwenguan)**

- **拼音与背诵** · 175 篇站内原文默认显示逐字带声调拼音。页眉的「显示拼音」开关全站生效，刷新后保留设置。挖空背诵会一并遮住对应拼音。
- **古文选篇** · 《桃花源记》《出师表》《岳阳楼记》《醉翁亭记》和《滕王阁序》均提供带标点原文、逐段译文和词语注释。
- **随堂测验** · 每篇 5 道题。答对显示绿色对勾，答错显示红色叉号和正确答案，两种状态都提供解析。也可按学段随机抽题。
- **学习记录** · 已学篇目与最近 30 次测验记录保存在当前浏览器。
- **国风插画** · 156 幅插画覆盖 157 个篇目页面。《卜算子·咏梅》和《七律·长征》提供站内解读与外部原文链接。

## 网站截图

以下截图来自当前上线的「诗文馆」。

### 首页

![首页的学段入口、《静夜思》插画和看图读诗选区](docs/screenshots/shiwenguan-home.webp)

### 古诗书库

![初中书库的年级、册次与搜索筛选，以及带国风插画的篇目卡片](docs/screenshots/shiwenguan-library.webp)

### 诗词详情

![《观沧海》的带声调拼音、原文和诗意解读](docs/screenshots/shiwenguan-poem.webp)

### 古文详情

![《岳阳楼记》的带声调拼音、古文原文和逐段译文](docs/screenshots/shiwenguan-prose.webp)

### 随堂测验

![《观沧海》随堂测验显示绿色对勾和回答正确提示](docs/screenshots/shiwenguan-quiz.webp)

![《观沧海》随堂测验显示红色叉号、正确答案和解析](docs/screenshots/shiwenguan-quiz-incorrect.webp)

## 篇目编排

篇目编排参照[人民教育出版社统编语文配套篇目](https://www.pep.com.cn/xw/zt/cp/zxxbbgsc/xxsgsc112/202204/t20220406_1976041.html)，并补入《卜算子·咏梅》和《七律·长征》。教材修订可能调整篇目或册次，可对照手头课本使用。

## 本地运行

网站使用原生 HTML、CSS 和 JavaScript。克隆或下载仓库后，用浏览器打开根目录的 `index.html`。也可在仓库根目录启动本地静态服务。

```bash
git clone https://github.com/kongbowoo/shiwenguan.git
cd shiwenguan
python -m http.server 8000
```

随后访问 <http://localhost:8000>。

| 文件 | 用途 |
| --- | --- |
| `index.html` | 网站入口与首页 |
| `style.css` | 页面样式与响应式布局 |
| `curriculum.js` | 分册目录、诗词原文及解读 |
| `secondary.js` | 初高中精选诗词、原文及解读 |
| `prose.js` | 古文原文、逐段译文、注释及随堂题 |
| `pinyin.js` | 站内原文及小序的拼音数据 |
| `app.js` | 搜索、阅读、测验及学习记录 |
| `punctuation.js` | 诗词标点规则 |
| `art/` | 篇目插画 |
| `fonts/` | 中文字体及许可证 |
| `docs/screenshots/` | 线上界面截图 |
