---
name: WriteDoc
description: 写、审查、重构文档时使用（尤其飞书文档 / 技术文档 / 画架构图 / 画图 / 工程指南 / 工作指南 / README）。强制执行：结论先行的金字塔结构、标题层级递进、少文字多表格与流程图、前后逻辑一致不重复论证、流程图优先直线不交叉且分层不超过 5 层、重点用蓝/红色高亮且少而精。工程类 how-to 文档额外要求区分"工作日志 vs 指南"、概念先行工具后置、明确 AI/人分工、本地绝对路径是毒。TRIGGER：用户说"写文档 / 整理文档 / 审查文档 / 写 README / 写飞书文档 / 工程指南 / 技术方案"，或要对段落级别以上的文档进行结构化输出。
inclusion: always
---

### 写文档的规范
- 当你在写文档的时候，最好先考虑下文档中需要有图片不，如果在写一个飞书文档，可以增加一些图片，让文档更好理解。图片可以用曲线/折线图/条形图等生成
- 如果一定要写md,那无法用图片，可以咨询下是否要生成html这样会更好
- 写文档要注重案例。不然阅读者可能看不懂，案例要清晰简单，如果是日志，也要说明一下。如果是现实案例，也可以。但这些一定要标注其中哪些地方是读者需要看的，可以加粗标红,但不要太多。
- 文档顶部需要有整个文档的总结性话术,结构化思维。金字塔思维。
- 写文档需要注意标题等级递进问题
- 写文档结论先行,先用一句高亮的话描述好下方要写的内容以及总结结论
- 写文档注意记得插图以及颜色区分,重点问题要标蓝色或者红色,但不要太多,只标注最重要的部分进行高亮
- 写文件过程中,文字不要太多,如果文字表达多的部分,可以用表格、流程图进行表述档时规范
- 要注意前后的逻辑,另外不要重复论证
- 语言尽量简洁,且有足够的支撑,让人无法反驳
- 能用流程图的地方,可以优先选择图来表示,画图不希望连接线交叉,分层级绘制,结构清晰明了。不要有太多曲线,尽量使用直线。
- 画图的时候,分层设计明确。但最多不要超过 5 层(架构全景图可放宽到 7-9 层,但每层内再分组)。

### 规划 / 技术方向类文档（标杆风格）

> 以用户认可的「技术方向规划」类文档为标杆（内部文档，不记录具体链接/标题；规划周期不限，三年/一年/半年都适用）。写同类文档直接按下面的结构、排版与配色执行。

- **整体骨架**：`为什么是这些方向（被打破的第一性原理）→ N 个方向一览 → 目标架构 → 阶段节奏 → 开放问题`。不要把结构改成纯文字堆叠。
- **顶部总结**：callout 浅蓝底，结构固定为
  - `一句话判断：……`（蓝字加粗，第一段）
  - 一句红线/判断（红字加粗，独立一段）
  - `N 个方向：`（加粗）+ 编号列表（方向名加粗，英文名可放括号里）
  - `其余投入，都是这些方向的支撑或门槛。`
- **第一性原理章**：说清 A) 事物的本质是什么 → B) 今天默认形态是哪些历史约束下的妥协（列成表：被打破的默认前提 / 历史成因 / 为什么现在失效 / 对应的新方向）→ C) 哪些约束在窗口期松动 → D) 因此长出新方向。再补 callout 说明「为什么拆成 N 个方向」「这不是 AI 功能/不是系统入口」的边界。
- **方向一览表（主表，核心排版）**
  - **5 列宽表**：`方向 | 背景与要解决的问题 | 小米现状 | 行业情况 | 关键工作`；**不要单独开第 6 列“验收指标”**，把它放进 `关键工作` 单元格里分两节
  - 用 `lark-table` 富单元格，列宽参考 `190,520,280,220,420`（总宽约 1600px；不要用 800px 窄表把内容挤成分号短语）
  - 方向列：`**方向中文名**` 换行 `（English Name）`
  - 背景单元格：加粗标签 + 冒号独占一行 + 换行；顺序固定 `**背景：**`（列点）→ `**问题：**`（另起段）→ `**目标**：`（一段话）
  - 关键工作单元格：`**关键工作**`（列点）→ 空行 → `**验收指标**`（列点）
  - 其他列（小米现状 / 行业情况）：用 `-` 列表，每行一个事实点，不要分号串句
  - 例（通用占位，不是真实业务内容）：
    ```markdown
    **背景：**

    - 现状问题一，描述现象。
    - 现状问题二，描述代价。

    **问题：**

    一句话概括要解决的核心矛盾。

    **目标**：一句话目标……
    ```
  - **关键：单元格里要写“故事”（背景→问题→目标→关键工作→验收指标），不是把要点用分号压成一行**
- **目标架构章**：浅蓝 callout 摘要（分层 1–4 点）→ 架构图 → 衔接表（衔接点 / 做法）→ 蓝字「衔接核心」callout → 边界分工表（角色 / 负责 / 不负责）→ 浅红「本方向明确不做」callout。
- **阶段节奏表**：4 列 `阶段 | 方向 1 | 方向 2 | 共同底座与里程碑`，列宽参考 `153,238,228,205`；按实际规划周期划分阶段（如 2027→2028→2029，或季度/半年），参考阶段命名 `定标准、做样板 → 规模化、补治理 → 系统化`；阶段名加粗。
- **开放问题**：编号列表；每条 `**主题**：问题？`，把最关键的未决风险用红字加粗。
- **案例 callout**：浅黄底，先给一句场景故事，关键系统名用蓝字加粗，反转/撤销等关键动作红字加粗。
- **格式硬要求**：
  - 必须分段/分点/短句，禁止大段纯文本
  - 重点（核心命题/结论）用 `<text color="blue">**…**</text>` 蓝字加粗；问题/风险/禁止用 `<text color="red">**…**</text>` 红字加粗；强调用 `**…**`
  - callout 必须显式写 `background-color`：结论/原理/架构=浅蓝，说明=浅绿，案例=浅黄，问题/不做=浅红
  - 表格必须用 `lark-table` 富单元格（见下方飞书 MCP 章节）
- **写完自检**：`doc_read` 检查有没有字面标签/`|` 字符串；`doc_list_blocks` 检查 callout 底色、table 列宽、单元格内是否解析出 bold/ordered/bullet 子块。

### 阅读审查文档
- 在用户让你阅读审查文档的时候,需要找到辩驳点

### 工程类文档特别要点(实战教训)

写"怎么做 X"的技术文档时,容易犯的错和修正:

- **区分"工作日志"和"指南"**。"这次我是怎么做的"属于工作日志,"以后别人遇到类似问题该怎么做"才是指南。写指南时,把本次具体的场景/数据/bug 压缩到"案例节选"一小节就够,主体要通用化(第三人称"遇到 X 时怎么办",而不是"本次我是怎么排查 X 的")。用户如果说"写得太和本次相关了",就是在提醒你跑偏了。

- **概念先行,工具后置**。不要上来就讲"怎么抓日志、怎么跑脚本"。先讲三件事:1) 这个问题是什么(定义 + 现象),2) 怎么判断自己遇到了(识别信号),3) 为什么难(痛点)。概念讲透,读者才知道自己的问题是不是属于这类,后面的步骤才有意义。

- **明确 AI 分工**。现在的工程流程里,日志解析、脚本生成、代码 patch 都可以交给 AI。独立一章讲"哪些步骤让 AI 做 / 人做什么决定",并给出**每步的提示词示例**。写成"人:复现/抓日志/做决定 | AI:切日志/画图/写 patch"这种对照清单,读者照着就能用。

- **本地路径是毒**。`/home/mi/...`、`~/work/...` 这种路径别人打不开,出现在文档里等于白写。替代方案(按优先级):
  1. 可以贴全文的(patch、脚本、配置)**直接贴文档正文**或附录代码块里,读者 copy 就能用
  2. 大二进制(截图、HTML 报告)用飞书/Wiki 的**附件上传**,不要给本地绝对路径
  3. 实在要提路径,用**相对路径 + 查找方法**(如"`~/.pub-cache/git/xxx-<hash>/...`,`<hash>` 通过 `grep ... package_config.json` 自查")

- **写完自检清单**:
  - [ ] 读者不在我的机器上,他能照着做吗?
  - [ ] 标题的"一二三"是"对未来读者的指引",不是"我这次的时间顺序"?
  - [ ] 每个本次才有的具体值(id、timestamp、commit hash)都压缩到案例里了?
  - [ ] 代码和脚本是贴出来的,不是指向本地文件的?

### 飞书 MCP 上传本地图片踩过的坑

用 `feishu-mcp-pro` 插入本地图片时,**两个条件必须同时满足**才能真上传:

#### 条件 1:URL 用四斜线 `file:////`

- ❌ `<image url="/home/mi/x.png"/>` — 无 scheme,`Failed to parse URL`
- ❌ `<image url="file:///home/mi/x.png"/>` — MCP 会吞一个 `/`,变成相对路径 `home/mi/...`,`ENOENT`
- ✅ `<image url="file:////home/mi/x.png"/>` — 四斜线,吞一个后剩下 `/home/mi/...`

#### 条件 2:必须用 `doc_append`,不能用 `doc_update`

这是更隐蔽的坑。实测:

| 工具 | 是否触发自动上传 |
|---|---|
| `doc_append` | ✅ 会真上传,返回 `images_processed: N`,image block 有有效 token |
| `doc_update insert-before / insert-after / replace` | ❌ 只插入 block 但**不上传图片**,token 永远是空字符串 |

返回都是 `success: true, blocks_added: 1`,**不看 `images_processed` 字段无法区分**。

#### 实战做法

想把图放在文档中间某位置(比如 §1 开头)时:
1. 用 `doc_append` 把图追加到**文档末尾**(得到有 token 的真图)
2. 用 `doc_update insert-before` 在目标位置插入**文字引用**(比如"图见文末附录")
3. 文末追加一节"附录:XX图",和图放一起

不要指望 `doc_update` 能把图塞到任意位置,做不到。

#### 识别和修复空 token 图

- `doc_list_blocks` 找 `block_type == 27` 且 `image.token == ""` 的 block
- `doc_delete_blocks_by_ids` 删掉
- 走上面"实战做法"重新插

### 飞书 MCP 表格单元格里不能放格式标签

markdown 表格单元格里写 `**bold**` / `<text color="...">` / `<callout>` 都会**破坏 table 解析**，整行被原样输出成字面 `| ... |` 字符串（连表格线都看得到）。

✅ 正确做法：
- 单元格内只放**纯文本 / 数字 / emoji**（✅、🔴、→ 等可以）
- 高亮 / 加粗 / 颜色放到表格的**前置段落**或**后置 callout**

```markdown
<text color="red">**4 月降至 27 亿，达标**</text>

| 时间 | 数值 |
|---|---|
| 4 月 | 27 亿 ✅ |

<callout color="green">**最终达标**：低于友商 33.3 亿。</callout>
```

### 飞书 MCP 不支持 heading 颜色属性

❌ `## 结论 {color="blue"}` → `doc_write` 直接 `Request failed with status code 400`。

文档说 heading attribute `{color="..." align="..."}` 支持，实测**不可用**。避免使用，结构靠 H2/H3 层级 + callout 区分。

### 飞书 MCP 黄底高亮（背景色）只能后处理，不能写在 markdown 里

实测：markdown 里**所有**背景色语法都不识别——`<text bg="yellow">`、`<text bgcolor>`、`<text background>`、`<text highlight>`、`<text style="background-color: yellow">`、`<text background_color>`、`<mark>`、`<highlight>`、`[bg:yellow]X[/bg:yellow]` 全部当字面文本输出。`<text>` **只支持 `color` 属性**（前景色）。

✅ **正确做法 = 两步走**：

1. 先 `doc_write` / `doc_append` 写**纯文本**（不带任何高亮标记）
2. 再用 `doc_update_color_text` 后处理：
   - 它支持 `[red bold bg:yellow]X[/red bold bg:yellow]` 方括号语法
   - 适用 block_type 2（普通段落）+ 12（bulleted list）+ 表格内的文本块
   - content 字段传完整块文本，目标值用括号包起来

定位目标 block：`doc_list_blocks` 找 block_type==2/12 + 文本匹配。表格内值是嵌在 cell 里的 type=2 文本块，按 cell 内容匹配能找到。

```bash
# 例子：把 "27 亿" 改成红字加粗黄底
doc_update_color_text(block_id=..., content="[red bold bg:yellow]27 亿[/red bold bg:yellow]")
```

返回 `text_element_style.background_color = 3` 即黄色。文本前景色常用：red=1 / orange=2 / yellow=3 / green=4 / blue=5 / purple=6 / gray=7。

### 飞书 MCP 富文本排版：callout 颜色 / lark-table 列宽 / 行内强调

实测（`@mi/feishu-mcp-pro`）：

#### 1. callout 必须显式写 `background-color`

不写时 block 里没有 `background_color` 字段，飞书会用默认底色，容易出现“高亮块颜色不对”。正确写法：

```markdown
<callout emoji="💡" background-color="light-blue">
内容
</callout>
```

合法取值：`light-red / red / light-blue / blue / light-green / green / light-yellow / yellow / light-orange / orange / light-purple / purple / pale-gray / light-gray / dark-gray`。

常用语义：💡 `light-blue`（结论/原理/架构）、⚠️ `light-yellow`（提醒/案例）、❌ `light-red`（问题/禁止/边界）、✅ `light-green`（成功/说明）。callout 内只能放文本、标题、列表、引用，不能放表格、代码块、图片。

#### 2. 行内强调：`<text color="blue">**关键词**</text>`

- 蓝字加粗：`<text color="blue">**核心命题**</text>` → 解析后 bold=true、text_color=5
- 红字加粗：`<text color="red">**要解决的问题**</text>` → text_color=1
- 普通加粗：`**强调**`
- `<text>` 只支持 `color`（前景色）；背景色仍需事后 `doc_update_color_text`
- 不要把 `<text>` / `**` 写进标准 Markdown 表格单元格，会破坏表格解析

#### 3. 控制表格列宽 / 单元格换行：用 `lark-table`

标准 Markdown 表格（`| --- |`）不能指定列宽，单元格里也不能放富文本；`<br/>` 在表格单元格里会**原样显示**。需要列宽或多段落单元格时改用飞书扩展：

```html
<lark-table header-row="true" column-widths="120,155,130,140,150,110">
<lark-tr>
<lark-td>

第一段

第二段

</lark-td>
<lark-td>

普通单元格

</lark-td>
</lark-tr>
</lark-table>
```

要点：
- `column-widths`：像素整数，每列 ≥50；可用 `*` 让该列自适应；个数必须等于列数；常规表 760–820px，**主表可像原规划那样做宽表（5 列约 1600px）**
- 单元格内容前后必须有空行；单元格内用**空行分段**即可真正换行，不用 `<br/>`
- **单元格支持完整富内容**：`**加粗**`、有序/无序列表（`-`）、多段落、行内标签；实测 block 会生成 bold text / ordered / bullet 子块。可以写“背景 → 问题 → 目标 → 关键工作 → 验收指标”的完整故事，不要压成分号短语
- 主表列宽参考：`190,520,280,220,420`（方向 / 背景与问题 / 小米现状 / 行业情况 / 关键工作）
- `header-row="true"` 表头居中；结构严格 `lark-table > lark-tr > lark-td`，不能嵌套，不要和标准 `| --- |` 表格混用
- 写完用 `doc_list_blocks` 检查 `table.property.column_width`（列宽）与 `callout.background_color`（底色）是否生效；检查单元格子块是否出现 paragraph/ordered/bullet

#### 4. 标准 Markdown 表格必须写分隔行

```markdown
| A | B |
|---|---|
| 1 | 2 |
```

漏掉 `|---|---|` 时，整张表会被当普通段落输出，正文出现字面 `| A | B |` 字符串。

#### 5. 查扩展语法：直接看 MCP 源码

不确定飞书 markdown 扩展写法时，查本机 npx 缓存：

```bash
grep -RIn "callout\|column_width" ~/.npm/_npx/*/node_modules/@mi/feishu-mcp-pro/dist/src/
# index.js 顶部有完整 syntax 说明；color-maps.js 有颜色枚举
```

### 飞书 MCP 写文档自检清单

`doc_write` / `doc_append` 大段 markdown 之前过一遍：

- [ ] 顶部有没有一句话总结？是否按用户已有规划文档的结构（如：方向一览表 → 目标架构 → 阶段节奏 → 开放问题）？不能只堆文字
- [ ] 是否分段换行？有没有大段纯文本？重点是否蓝字加粗、问题是否红字加粗、强调是否加粗？
- [ ] callout 是否显式写了 `background-color`？
- [ ] 标准 Markdown 表格是否写了 `|---|---|` 分隔行？单元格是否纯文本/数字/emoji（没有 `**` / `<text>` / `<br/>`）？
- [ ] 需要列宽或单元格内换行时，是否改用 `lark-table` + `column-widths`？
- [ ] 标题没有 `{color="..."}` / `{align="..."}` 属性？
- [ ] 图片是 `file:////` 四斜线 + 用 `doc_append`（不是 `doc_update`）？
- [ ] 黄底高亮**没**写在 markdown 里？（需要的话先写纯文本，事后用 `doc_update_color_text` 加 `[bg:yellow]X[/bg:yellow]`）
- [ ] 写完用 `doc_read` 看一下，正文里有 `| 4 月 | 27 亿 |` 这种字面字符串就是表格炸了

### 飞书 MCP 白板（board_ops）画分层架构图踩过的坑

用 `board_ops` 在飞书文档里画分层架构图/流程图,有两个大坑,踩过一次就别再踩:

#### 坑 1:mermaid 自动布局会打乱分层顺序,不能用于严格分层图

`board_ops import_diagram` 或在 markdown 里写 ` ```mermaid ` 会转成白板节点,但**自动布局引擎不保证保留 subgraph 的声明顺序**——五层 `flowchart TB` 声明的 L1→L5,渲染出来可能变成 L5 在最上面、L3 在最下面,并且大量用曲线连接、互相交叉。这与"分层清晰、直线不交叉"的要求直接冲突。

✅ 正确做法:分层要求严格(architecture/流程图有明确层级)时,**不要用 mermaid**,改用 `board_ops create_nodes` 手工指定每个节点的 `x`/`y` 坐标,连线用 `shape: "straight"` 强制直线。放弃自动布局的省事,换取布局可控。

#### 坑 2:`fill_color_type` 必须是 `1`,否则自定义颜色被静默重写成默认蓝

这是最隐蔽的坑,**返回永远 success,不报错,但颜色全变了**:

- ❌ `style: {fill_color: "#ffb266", fill_color_type: 0}` → 写入成功,但读回来 `fill_color` 变成了 `"#2271e0"`(飞书默认蓝),你设的橙/绿/红/灰全部被吞
- ✅ `style: {fill_color: "#ffb266", fill_color_type: 1}` → 颜色原样保留

`fill_color_type: 0` 语义上是"跟随主题色/无效自定义",`1` 才是"使用自定义 hex"。**所有 `composite_shape` 节点的 fill_color、以及 connector 的 border_color,都要显式加 `_color_type: 1`**,否则整张图会变成清一色蓝块。

排查方法:改完颜色后**必须** `get_nodes` 读回来看 `fill_color` 字段是否还是你设的值,不能只看 `create_nodes` 的 `success` 返回——它对颜色被吞这件事完全不报错。

#### 白板没有"清空/更新节点"接口,画错了只能换新白板

`board_ops` 只有 `create_nodes`(新增),没有 update/delete 节点的动作。一旦白板里混进了自动布局的 mermaid 节点或错误颜色的节点,**新建节点只会叠加在旧节点之上**,不会替换。

✅ 正确做法:画错了不要在同一个 `whiteboard_id` 上"打补丁",直接：
1. 用 `doc_append` 追加一段占位 ` ```mermaid ` 内容,拿到一个全新的 `board` block 和 whiteboard_id
2. 在这个干净的白板上用 `create_nodes` 一次性正确画完
3. `doc_delete_blocks_by_ids` 删掉旧的错误白板 block 引用

#### 图形/文本字段枚举值踩坑

`create_nodes` 对枚举字段校验很严,传错值直接 `field validation failed`(不会静默降级):

- 顶层 `type` 没有 `"text"`,普通文字节点要用 `"text_shape"`
- `composite_shape.type` 没有 `"rectangle"`,矩形要用 `"rect"`;圆角矩形是 `"round_rect"`

不确定枚举值时,先拿一两个节点试写再 `get_nodes` 读回确认,别按直觉猜英文单词。

---

### 画图工具 · drawio MCP

画**架构图 / 流程图 / 分层图 / 时序图 / 状态机**时,用 drawio MCP
(仓库:https://github.com/DayuanJiang/next-ai-draw-io)。

**检查是否已安装**:

```bash
claude mcp list | grep drawio
```

看到 `drawio: ... - ✓ Connected` 就是装好了,跳过安装步骤直接用。

**未装则安装**(仅新机器首次):

```bash
claude mcp add --scope user drawio -- npx -y @next-ai-drawio/mcp-server@latest
```

装完 `/exit` 重开 Claude Code 生效。

**画图时注意**(踩过的坑):

- 画布保持 **800×600** 单页,不要超
- 连线用正交直线(`orthogonalEdgeStyle`),不允许交叉
- 修改已有元素前**必须先调 `get_diagram` 再调 `edit_diagram`**(协议强制)
- 注意检查画图不要有遮挡，可以适当动态调整文字。
