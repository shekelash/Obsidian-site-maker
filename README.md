# Obsidian-site-maker 一键成站
自用Obsidian笔记转静态网页插件，Claude老师写的。
跟数字花园比起来更像传统意义的网站。选中索引文件即可将索引+笔记一齐导出为静态网站。只支持base索引。

## 能做什么

- **保留链接关系**：`[[双链]]`、`[[笔记#标题]]`、图片、标注块（含折叠和自定义类型的颜色、图标）都会保留。
- **Base 支持**：卡片、表格、列表三种视图；支持筛选、排序、分组、公式列和常用函数（见下）。
- **随机抽取**：用 `random()` 公式加 `limit` 的 Base，网页每次打开随机显示 N 条，并带“换一批”按钮。
- **左侧导航**：只列出您勾选的页面，平铺无层级，按别名（`aliases` 属性，没有则用文件名）的拼音和字母顺序排列；当前页面高亮。导航下方显示当前页的标题大纲（至少两个标题时出现，最多三级），样式与导航一致，阅读时自动高亮当前小节。窄屏（手机）自动收进“☰ 目录”按钮。
- **搜索**：导航顶部有搜索框，结果直接显示在导航里。可搜标题、别名、所有 YAML 属性的值、出链和反链的笔记标题（含没导出的，显示为灰色“未导出”）；多个关键词用空格分隔，需同时满足。搜索数据只在第一次点搜索框时加载，双击打开也能用。
- **搜索**：导航顶部的搜索框可搜索标题、别名、YAML 属性值、出链和反链的笔记标题；输入时在导航里即时显示结果，按回车或点“查看全部”跳到完整结果页（`search.html`）。
- **随机列表里的笔记**：只出现在随机视图里的笔记，底部显示“← 返回上一页 / ↑ 回到顶部 / 再随机一篇 →”。
- **上一篇 / 下一篇**：内容页底部按它所在 Base 列表的顺序显示，中间有“回到顶部”（随机视图里的笔记不生成）。
- **标题**：页面大标题和浏览器标签使用别名。
- **嵌入笔记**：单独一行的 `![[笔记]]`、`![[笔记#标题]]`、`![[笔记#^块]]` 会展开成正文（最多嵌套 3 层）；只有已导出的笔记才会展开，其余显示“未导出的嵌入内容”。
- **导出报告**：每次导出在文件夹里生成 `导出报告.txt`，列出问题和提示（找不到的图片、指向未导出笔记的链接等）；完成提示里有“打开文件夹”按钮。
- **自定义网站标题**：支持 Markdown 和 HTML，默认居中。
- **离线可用**：导出的是普通网页文件，双击 `index.html` 即可打开，也可放到任意静态托管服务。

## 怎么用

1. 点击工具栏的地球图标（或 `Ctrl/Cmd+P` 运行“导出网站”）。
2. 填网站标题和导出文件夹名；勾选要导出的笔记和 `.base` 文件（可勾选整个文件夹）；选择打开网站后的第一页。
3. 点“开始导出”。网站生成在仓库的导出文件夹（默认 `一键成站导出`）里，打开其中的 `index.html`。

“自动包含 Base 列出的笔记”默认开启：只需勾选带 Base 的笔记或 `.base` 文件，它列出的笔记会一起导出（只扩展一层，也不会因正文里的链接继续带出笔记）。

## Base 支持的写法

- **运算符**：`+ - * / %`、`== != > < >= <=`、`&& || !`
- **属性**：`note.xxx` / 直接写属性名、`file.*`（name、basename、path、folder、ext、size、ctime、mtime、tags、links、embeds、properties）、`formula.xxx`
- **文字**：contains、containsAll、containsAny、startsWith、endsWith、isEmpty、lower、replace（普通文字）、repeat、reverse、slice、split、title、trim、length
- **列表**：contains、containsAll、containsAny、isEmpty、join、reverse、slice、sort、unique、flat、length
- **数字**：abs、ceil、floor、round、toFixed
- **日期**：now()、today()、date()、duration()、日期加减（如 `now() - "1 week"`）、year/month/day 等字段、format()、time()、relative()
- **文件**：hasTag、inFolder、hasProperty、hasLink、asLink
- **其他**：if()、max()、min()、number()、list()、random()、link()、escapeHTML()、html()、isTruthy、isType、toString
- **视图设置**：limit、groupBy、groupOrder、order、columnSize、cardSize

## 目前的限制

- 不支持：正文全文搜索、Dataview、看板和地图视图、`this`、`file.backlinks`、正则表达式、列表的 map/filter/reduce、`image()`/`icon()`、汇总行（summaries）、封面图。
- 遇到不支持的写法，页面上会写明“这个 Base 无法导出”和原因，不会悄悄给出错误结果。
- 公式里的 `now()`、`today()`、`random()` 在**导出时**计算（随机视图除外，它在网页里每次重新抽取）。
- 块链接（`[[笔记#^xxx]]`）只会跳到笔记开头。

## 注意事项

- 只有勾选的笔记会导出；链接到未导出笔记的地方显示为纯文字。
- 开启“自动包含”时，查询整个仓库的 Base 会把符合条件的笔记全部导出，请先确认其中没有私密内容。
- 每次导出会清空目标文件夹里的 `notes` 和 `files` 目录，请不要在里面放自己的文件。
- 仅支持桌面端 Obsidian，需要 1.10.0 或更高版本。

## 安装与更新

1. 把 `site-maker` 文件夹（含 `main.js`、`manifest.json`、`README.md`）放进仓库的 `.obsidian/plugins/` 里，在“第三方插件”里启用“一键成站”。
2. 从旧版本（ID 为 `base-html-export`）升级：先在插件列表里关闭旧插件；新插件第一次启动时会自动导入旧插件保存的设置（上次勾选的内容、网站标题、导出文件夹名）；确认没问题后再删除旧文件夹。
