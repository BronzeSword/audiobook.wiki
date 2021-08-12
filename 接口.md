### 1.分类列表 /api/category

入参：
无

出参：

categoryId：分类id

name：分类名称

### 2.文章排行 /api/audio/article_rank
入参：

keyword：关键字

categoryId：分类id

### 3.文章列表  /api/audio/article
入参：

keyword：关键字

categoryId：分类id

pageNumber：第几页

pageSize：每页几个

Sort: 时间排序填date，热度排序填hit

出参：

articleId：文章id

author：作者

title：标题

thumbnail：缩略图

statusStr：完结状态

categoryId：分类id

categoryName：分类字符串

createdAt：创建时间

hit：热度

### 4. 文章详情 /api/audio/article/633

入参：
文章id放在url里

出参：

articleId：文章id

author：作者

title：标题

thumbnail：缩略图

statusStr：完结状态

categoryId：分类id

categoryName：分类字符串

createdAt：创建时间

hit：热度

videoUrl：视频地址

body：正文







