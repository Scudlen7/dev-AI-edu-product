<p align="center">
  <a href="https://scudlen7.github.io/dev-AI-edu-product/">
    <img src="assets/cover.png" width="100%" alt="AI GeoGebra · 交互式数学工坊。点击打开课程汇报。">
  </a>
</p>

<p align="center">
  <strong><a href="https://scudlen7.github.io/dev-AI-edu-product/">打开期末汇报</a></strong>　·　<a href="https://47.123.3.22/">体验在线平台</a>　·　<a href="https://github.com/Scudlen7/AIGeoGebra">查看产品源码</a>　·　<a href="README.en.md">English</a>
</p>

<p align="center">华东师范大学　《智能教育产品研发》　严明华</p>

## 画板量了 EQ，助手却说 EQ 和 EP 一样长

我先请助手画一个平行四边形和它的两条对角线，接着追问了两次。画板一共执行了 19 条命令。助手最后说，**EQ = EP**。

我展开作图记录，最后一条命令是 `s1 = Segment(E, Q)`。那 EP 呢？我用坐标算了一遍 EP，又在 GeoGebra 里重放原来的命令，补测了这条线段。

| 线段 | 怎么得到的 | 长度（约） |
| --- | --- | ---: |
| EQ | 原会话中画板返回的读数 | 1.726 |
| EP | 坐标计算和画板补测，两者一致 | 3.021 |

打开[课程汇报](https://scudlen7.github.io/dev-AI-edu-product/)后按 <kbd>O</kbd>，选择第 8 页「用实测验收回答」，可以逐条核对原始回答、19 条命令和补测过程。

## 从课堂原型到在线画板

最初我用这个仓库演示学生怎样提问、看图和追问。那时画板按预设脚本作图。现在，[AI GeoGebra](https://47.123.3.22/) 可以读中文题目、题图和 PDF，让模型调用 GeoGebra 作图、测量，再把画板的读数交回模型。学生可以拖动图形，也可以在同一张图上继续提问。

平台支持平面几何、空间几何、函数绘图、概率分布、科学计算和符号计算。第一次体验可以在首页选择 **圆中的直角 → 课堂演示**。沿上半圆拖动点 P，看看三角形的三个角分别怎样变化。这个例子无需登录，也不调用模型。

开发中我负责需求、方案和验收，AI 辅助编写代码。汇报里有三个可以对照源码的问题。

- **画板接受了命令，为什么交点是两个问号？** 垂足落在线段外。程序把[未定义的坐标](https://github.com/Scudlen7/AIGeoGebra/blob/e10eda92327f2751aee889e1c9c236c209f52f48/src/board-exec.ts#L225-L233)交回模型，助手改用线段所在的直线求交。
- **画错一步，要从头再画吗？** 对象名写错时，保留成功的步骤。原有对象意外消失时，程序尝试[恢复执行前的快照](https://github.com/Scudlen7/AIGeoGebra/blob/e10eda92327f2751aee889e1c9c236c209f52f48/src/chat.ts#L238-L262)。
- **没有新消息，怎样记住学生刚拖过的点？** [监听画板变化](https://github.com/Scudlen7/AIGeoGebra/blob/e10eda92327f2751aee889e1c9c236c209f52f48/src/App.tsx#L289-L292)，把最新画板和当时的对话分别保存在同一条会话中。

### 第 9–10 页 · 同一百道题，两个版本

EQ 和 EP 来自一次独立会话。为了看清类似的错误有多少，我让两个版本各答了[同一套 100 道新题](https://github.com/Scudlen7/AIGeoGebra/blob/abc6a00fae951eb47ee31e96ff665bc76cf60bde/tests/eval/conclusions.md)。默认版有 78 题通过画板检查，其中 8 题的讲解有误，最终 **70 题**两项都通过。第 9 页可以逐题查看这 8 个例子。

候选版平均每题少用 **26.39%** 的 Token，最终通过 **68 题**。这次对照还不足以确认换版后能保持原来的质量，我保留了默认版。第 10 页的「六项指标详情」列出了统计口径和分母。模型误报完成率由事后复核补算，[公开逐题表](https://github.com/Scudlen7/AIGeoGebra/blob/abc6a00fae951eb47ee31e96ff665bc76cf60bde/tests/eval/agent-conclusions.csv)没有这项标签。

## 放映与离线使用

[在线放映](https://scudlen7.github.io/dev-AI-edu-product/)共 11 页，讲述约 6 分钟。第 4 页在新标签页打开平台，留出两三分钟现场演示。切回汇报后按 <kbd>→</kbd>，接着看程序怎样处理作图错误。

| 操作 | 快捷键 |
| --- | --- |
| 翻页 / 打开目录 | <kbd>←</kbd> <kbd>→</kbd> / <kbd>O</kbd> |
| 全屏 / 关闭弹窗 | <kbd>F</kbd> / <kbd>Esc</kbd> |
| 本页讲稿 / 独立演讲者窗口与计时 | <kbd>N</kbd> / <kbd>P</kbd> |

**离线放映**　打开 [docs/index.html](docs/index.html)，点击 GitHub 文件工具栏的 **Download raw file**，用浏览器打开下载的 HTML。字体、截图、讲稿和源码摘录已内嵌。访问在线平台和 GitHub 源码需要网络。

**仓库结构**　GitHub Pages 从 `main` 的 `/docs` 目录发布。根目录的 [index.html](index.html) 保留了早期静态原型，使用模拟数据。[正式平台的开发与部署说明](https://github.com/Scudlen7/AIGeoGebra#本地运行)随产品源码维护。

[MIT 许可证](LICENSE)
