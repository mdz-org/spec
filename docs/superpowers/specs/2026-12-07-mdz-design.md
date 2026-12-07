# MDZ：Markdown 归档格式设计文档

- 日期：2026-12-07
- 状态：草案，待批准
- 目标版本：v0.1
- 范围：规范正文（中英）、JSON Schema、示例包、Rust 参考 CLI

## 1. 意图

AI 已经成为 Markdown 的主要读写者。今天把"一份或多份 md + 附件"交给另一个系统，常见做法是散文件夹、多个独立文件，或者塞进 zip 让接收方去猜。MDZ 定义一个最小、可校验、可确定性打包的容器：**解压后就是一个普通 Markdown 目录，`.mdz` 是这个目录的标准 zip 打包**。

先定格式、后做人类渲染。人类可读性不是待办事项，而是"目录即本体"的直接结果：任何 Markdown 渲染器打开解压目录即可阅读。真正后置的是"好看"——主题、封面、版式、翻页。

## 2. 目标

1. 一个 `.mdz` 同时能装一份文档和一组文档：同一份 schema，`documents.length == 1` 时退化为单文档包。
2. Agent 不用专用工具就能读：`unzip` + 普通相对路径 + `mdz.json`。
3. Agent 和人类不用专用工具就能写：直接编辑解压目录，`mdz check` 兜底。
4. 打包结构确定：同内容产出同条目集、同顺序、同时间戳、同内容；参考实现额外保证同字节。
5. 机器可校验：manifest + JSON Schema + 稳定错误码。
6. 人类可读性作为副产品：解压目录直接可渲染。

## 3. 非目标（v0.1）

- 渲染器 / 查看器、主题、分页、PDF 导出
- 加密、DRM、数字签名
- 增量更新、补丁、包注册中心
- 标题锚点校验、自动目录生成
- zip64 / 超大包：v0.1 拒绝需要 zip64 的输入（单文件或归档 > 4 GiB、条目数 > 65,534（含 manifest）；`0xFFFF` 是读方的 zip64 哨兵），v0.2 再议
- 替代 EPUB / DOCX / JAR

## 4. 反目标（技术上成立也算失败）

- 为容器发明 Markdown 方言，正文不再是标准 Markdown
- 内容编辑必须经过 CLI（目录必须保持手工可编辑）
- manifest 与文件系统形成两个真相源并逐渐漂移
- 把易变派生数据（token 数、向量摘要）写进格式
- 人类可读性被无限期后置

## 5. 约束

- 只用标准 ZIP（APPNOTE 6.3），不引入自定义二进制头
- 正文只用 CommonMark；GFM 表格 / 任务列表可选，不影响解析
- 链接只用标准相对 URL 解析
- manifest 是 JSON，UTF-8，无 BOM
- 参考实现 Rust stable，无网络，不写 `unsafe`（依赖内部除外）
- 中英双语规范同步维护

## 6. 候选方案与选择

- **A 极简约定（jar 式）**：固定 `mdz.json` + `doc.md` + `assets/`，manifest 只有两三个字段，无校验。规范最短，但缺文件、多余文件、断链、id 重复都检测不到；多文档只能靠命名约定，约定承载语义后必然失控。
- **B 清单即索引，目录即本体（选中）**：目录是规范形态，`.mdz` 是确定性 zip；根级 `mdz.json` 是唯一索引；普通相对路径链接；`mdz check` 做结构校验；封条可选。同时满足"AI 直接编辑目录"和"工具严格校验"。
- **C EPUB 式多层描述**：`mimetype` → `META-INF/container.json` → `mdz.json` → 内容。扩展空间大，但三层跳转对 agent 是纯成本，v0.1 用不到，且破坏"目录即本体"。不采用。

选择 B 的理由：它让"目录可手工编辑"和"可严格校验"同时成立；A 只有前者，C 用不到自己的扩展性。

## 7. 设计

### 7.1 术语与一致性用语

- **包（package）**：一份 MDZ 内容，存在两种形态——目录形态与 `.mdz` 形态。
- **规范形态**：目录。`.mdz` 是该目录的打包，解压必须还原出等价目录。
- MUST / SHOULD / MAY 按 RFC 2119 与 RFC 8174 使用。

### 7.2 容器

- 扩展名：`.mdz`
- 媒体类型：`application/mdz+zip`（暂定，未在 IANA 注册；命名冲突风险见第 9 节）
- ZIP 内条目名用 UTF-8，通用标志位 bit 11 置位
- `mdz.json` MUST 是 ZIP 的第一个条目，且 MUST 以 STORED（不压缩）方式存储，便于低成本识别与提取
- 不加密、不分卷、无归档注释、无条目注释
- 不需要 zip64 时 MUST NOT 输出 zip64 结构
- 归档内 MUST NOT 写入目录条目（目录由文件路径隐含）

### 7.3 清单 `mdz.json`

位于包根，不列入 documents 或 assets。UTF-8，无 BOM。示例：

```json
{
  "specVersion": "0.1",
  "entry": "doc.md",
  "documents": [
    { "id": "intro", "path": "doc.md", "title": "引言", "summary": "为什么需要 MDZ", "order": 1 }
  ],
  "assets": [
    { "path": "assets/figure.png", "mediaType": "image/png" }
  ],
  "presentation": {
    "title": "MDZ 设计文档",
    "description": "单文档包示例",
    "cover": "assets/figure.png",
    "language": "zh"
  }
}
```

字段表：

| 字段 | 必填 | 说明 |
|---|---|---|
| `specVersion` | 是 | `major.minor` 字符串，如 `"0.1"` |
| `entry` | 是 | MUST 是 `documents` 中某个 `path` |
| `documents` | 是 | 数组，长度 ≥ 1 |
| `documents[].path` | 是 | 包内相对路径，MUST 以 `.md` 结尾（不区分大小写） |
| `documents[].id` | 否 | 包内唯一短标识；缺省时以 `path` 为准 |
| `documents[].title` | 否 | 人类可读标题 |
| `documents[].summary` | 否 | 一行摘要，供 agent 路由；SHOULD ≤ 200 字符 |
| `documents[].order` | 否 | 整数；缺省排序见 7.8 |
| `documents[].sha256` | 否 | 封条，小写十六进制 |
| `assets` | 是 | 数组，可为空 |
| `assets[].path` | 是 | 包内相对路径；MUST NOT 以 `.md` 结尾 |
| `assets[].mediaType` | 是 | IANA 媒体类型；未知用 `application/octet-stream` |
| `assets[].sha256` | 否 | 封条，小写十六进制 |
| `presentation` | 否 | 非规范性渲染信息：`title` / `description` / `cover` / `language`（BCP 47） |
| 未知顶层字段 | — | 读方 MUST 忽略；写方 SHOULD 保留 |

`presentation.cover` 若存在，MUST 是某个 asset 的 `path`。

### 7.4 路径与命名

- 包内相对 POSIX 路径，分隔符为 `/`
- MUST NOT：以 `/` 开头、含 `..` 或 `.` 段、含空段、含反斜杠、含 NUL 或控制字符、以 `/` 结尾
- 条目名 MUST 为 NFC 规范化形式
- 包内 MUST NOT 存在两个仅大小写不同的路径（跨平台安全）
- 路径按 UTF-8 字节序比较

### 7.5 文档、资源与清单完整性

- 除 `mdz.json` 外，包内每个文件 MUST 恰好出现在 `documents` 或 `assets` 之一，且只出现一次
- 清单中每个 `path` MUST 在包内存在
- `documents` 中条目媒体类型固定为 `text/markdown`；`.md` 文件出现在 `assets` 中是错误
- YAML front matter 允许存在，v0.1 不解释

### 7.6 链接

- 正文中的链接与图片使用标准 Markdown 相对链接，按所在文件位置解析
- v0.1 校验内联链接 / 图片与引用式链接定义
- 校验时去掉 fragment 与 query，做百分号解码后再解析
- 指向包内的链接 MUST 解析到存在的条目，且 MUST NOT 逃出包根
- 带 scheme 的链接（`http:`、`mailto:` 等）不校验；`/` 开头的根绝对路径视为错误
- 标题锚点不校验

### 7.7 确定性打包

规范要求（结构确定性）：

1. `mdz.json` 为第一个条目；其余条目按路径 UTF-8 字节序升序
2. 所有条目时间戳固定为 ZIP 纪元：DOS date `0x0021`（1980-01-01），DOS time `0x0000`
3. 压缩方法：`mdz.json` 为 STORED；已知已压缩类型（png/jpg/jpeg/gif/webp/avif/mp3/mp4/webm/ogg/opus/flac/zip/gz/xz/zst/woff2/7z）为 STORED；其余（含 md/txt/json/yaml/csv/svg/html）为 DEFLATE
4. 不写 extra field、不写 data descriptor、外部属性固定为 `0100644 << 16`
5. 版本需求 20
6. v0.1 MUST NOT 产出 zip64；需要 zip64 的输入 MUST 被拒绝（见 7.12）

**跨实现边界**：DEFLATE 的不同实现会产生不同字节，规范只保证上述结构确定性；**字节级可复现由参考实现保证**（同版本同配置）。内容缓存与寻址应使用每文件 `sha256`，不要依赖整包字节哈希。

读取顺序：`documents` 先按 `order`（缺省视为正无穷）升序，同序再按 `path` 字节序；`entry` 是阅读起点，不必排第一。ZIP 条目顺序与阅读顺序无关。

### 7.8 封条（可选完整性）

- 默认不封条：agent 会直接改解压目录，强制哈希只会制造阻力
- `pack` MUST NOT 修改输入目录；封条只写入归档内的 manifest 副本
- 普通 `pack` 会校验已存在的 `sha256`（陈旧即失败），并逐字节复制 `mdz.json`，保留手写格式与未知字段
- `pack --seal` 跳过陈旧 `sha256` 的校验并重算，归档内 manifest 会重新序列化，未知字段按原值保留
- `mdz check` 对已存在的 `sha256` 做校验；`--require-seal` 在缺失时报错
- 整包哈希不写入 manifest（无法自包含），由外层（文件名、URL、发布记录）承担

### 7.9 校验规则（`mdz check`）

校验分两级，错误码稳定。除清单本身无法解析外，MUST 收集全部错误，不因首个失败停止；输出顺序固定为规则层级、路径字节序、错误码。

1. `mdz.json` 存在、UTF-8、JSON 合法、通过 schema 校验
2. `specVersion` 的 major 受支持
3. 路径规则（7.4）与大小写 / NFC 唯一性
4. 清单完整性（7.5）
5. `entry` 属于 `documents`；`id` 唯一；`presentation.cover` 属于 assets
6. 包内相对链接可解析且不越界（7.6）
7. 存在封条时哈希匹配
8. 检查 `.mdz` 时额外校验 ZIP 层：条目名唯一、无路径穿越、方法为 0 或 8、未加密、无 zip64（v0.1）

两级：

- **可读（readable）**：规则 1–8 中除 7.7 生产者规则外的全部检查。第三方 packer 产出的包只要结构合法即通过。
- **规范（canonical）**：在可读之上额外校验 7.7 的全部生产者 MUST：首条目为 STORED 的 `mdz.json`、固定时间戳、压缩方法、无 extra field / data descriptor、外部属性、无 zip64、无注释。

`mdz check` 默认只做可读校验，`--canonical` 叠加规范校验；`mdz pack` 产出的包 MUST 同时满足两级。

错误码按前缀分组（如 `E1xx` 清单、`E2xx` 路径、`E3xx` 清单完整性、`E4xx` 链接、`E5xx` ZIP、`E6xx` 封条），具体编号由实现定稿并写入规范。`--json` 输出机器可读诊断。

### 7.10 安全

解包 MUST 拒绝：`..` 路径、绝对路径、盘符、反斜杠、符号链接与非普通文件、重名条目；解包 MUST NOT 写到目标目录之外。清单路径规则同样防止穿越。

### 7.11 版本与演进

- `specVersion` 采用 `major.minor`；minor 只做增量（新增可选字段），major 可破坏兼容
- 读方遇未知 major MUST 拒绝；遇未知 minor SHOULD 接受并忽略未知字段
- 未知顶层字段 MUST 被忽略；写方 SHOULD 保留

### 7.12 CLI（参考实现）

```text
mdz pack   <DIR> [-o FILE] [--seal] [--json]
mdz unpack <FILE> [-d DIR] [--json]
mdz check  <DIR|FILE> [--canonical] [--require-seal] [--json]
```

- `pack` 先校验，未通过则拒绝打包；MUST NOT 修改输入目录
- `pack` 逐字节复制 `mdz.json`；`--seal` 时重算哈希并重新序列化归档内副本
- 需要 zip64 的输入以 `E5xx` 拒绝（v0.1）
- 退出码：`0` 通过；`1` 校验失败；`2` 用法错误；`3` IO 错误
- `--json` 输出 `{"ok":bool,"specVersion":"0.1","errors":[{"code","path","message"}],"warnings":[{"code","path","message"}]}`；IO 错误时 `errors`/`warnings` 为空、消息留在 stderr、退出码 3
- `mdz init`（生成最小 `mdz.json`）是否进入 v0.1 由构建者决定

### 7.13 规范文档形态

- 中英文同为规范文本，结构、章节编号、锚点一一对应
- 两版冲突视为规范缺陷；以一致性和符合性测试向量为准
- MUST 在同一次提交内同步更新两版
- 实现 SHOULD 通过规范仓库的全部适用向量；向量是两版冲突时的仲裁依据
- 若 1.0 前转向国际推广，可将英文版改为 normative、中文版改为对照译文

### 7.14 参考实现结构

```text
mdz/                    Cargo 单 crate（lib + bin）
  src/main.rs           CLI 入口
  src/cli.rs            参数与退出码
  src/manifest.rs       manifest 类型、序列化、schema 对应
  src/zip/write.rs      确定性 ZIP 写入
  src/zip/read.rs       ZIP 读取与安全检查
  src/validate.rs       7.9 校验规则
  src/links.rs          Markdown 链接提取与解析
  src/error.rs          稳定错误码
  tests/                单元 + 符合性测试
spec/SPEC.zh.md         中文规范
spec/SPEC.en.md         英文规范
schema/mdz.schema.json  JSON Schema 2020-12
examples/hello/         单文档包
examples/handbook/      多文档包
conformance/            有效 / 无效测试向量
```

ZIP 写入优先评估 `zip` crate 能否配置出 7.7 要求的输出（无 extra field、固定 flag、无 data descriptor）；不能则实现最小 ZIP writer（本地头 + 中央目录 + EOCD）。读取可用 `zip` crate，但必须叠加 7.10 的拒绝规则。

平台：v0.1 正式支持 Linux；macOS / Windows 保持可移植但不进入符合性 CI。输入目录中非 UTF-8 或非 NFC 的文件名 MUST 被拒绝（E2xx），并给出可操作提示；v0.1 不做自动重命名。

## 8. 交付物与里程碑

- **M1** 规范正文（中英）+ JSON Schema + manifest 示例 — 可独立审阅
- **M2** Rust `pack`（目录 → 确定性 `.mdz`）+ `check`（目录）
- **M3** `unpack` + `.mdz` 读取与安全检查
- **M4** 两个示例包 + 符合性测试向量（可读 / 规范两级）+ CI（含 pack 两次字节相等）
- **M5** 双语对齐检查（章节 / 锚点）纳入 CI

### 8.1 仓库与发布

开发期保持单仓。v0.1 完成后拆为：

- `mdz-org/spec`：规范正文（CC-BY-4.0）、JSON Schema 与符合性向量（Apache-2.0）、示例包；版本独立（`v0.1.0`）。
- `mdz-org/rust`：参考 CLI（MIT OR Apache-2.0），README 声明所实现的 `specVersion`。
- `mdz-org/.github`：组织 profile、模板、安全策略。
- 后置：`mdz-org.github.io`（网站 / playground / 阅读器）、按需求出现的 `python` / `js` SDK。

Rust 仓库的测试通过 `MDZ_SPEC_DIR` 定位规范仓库（默认 `CARGO_MANIFEST_DIR`）；拆分后 CI 按 tag clone `spec` 并设置该变量。拆分使用 `git filter-repo` 保留作者信息；建仓、push、tag、发布均属对外动作，单独确认。

## 9. 风险与取舍

- **DEFLATE 跨实现字节差异**：已在 7.7 明确边界；缓存用每文件哈希。早前对话中"同内容同字节"是简化说法，以此处为准。
- **大小写 / NFC 碰撞**：规范禁止，校验器拒绝。
- **清单手写摩擦**：schema 保持小；`check` 提供修复建议。
- **命名冲突**：公开检索未返回有效结果，不能证明 `.mdz` / `application/mdz+zip` 未被占用；发布前需再查 IANA 与常用扩展名表。
- **范围蔓延到渲染**：非目标已列明；渲染作为独立项目。
- **双语漂移**：同提交更新 + CI 对齐检查。

## 10. 留给构建者的决定

- `zip` crate 配置 vs 自写最小 ZIP writer（判定标准见 7.14）
- 媒体类型推断表（扩展名 → media type）
- 错误码具体编号与 `--json` 诊断字段
- `mdz init` 是否进入 v0.1
- 符合性测试向量的格式（JSON + 预期错误码）
- 双语锚点对齐检查的实现方式

## 11. 对话中我做的判断（便于审查）

1. 根级 `mdz.json`，不设 `META-INF/`：少一层跳转，服务 agent 优先。
2. `mdz.json` 作为首条目且 STORED：低成本的类型识别与提取。
3. 链接只允许普通相对路径；`id` 仅是 manifest 元数据，不参与链接寻址（不发明 `mdz://` scheme）。
4. 默认不封条，`--seal` 显式开启：优先 agent 直接编辑体验。
5. ZIP 不写目录条目：简化确定性。
6. `assets[].mediaType` 必填：让包自描述，packer 负责推断。
7. 未知顶层字段忽略、写方尽量保留：为 minor 演进留路。
8. 中英均为规范文本；1.0 前可改为英文 normative。
9. 字节级可复现只由参考实现保证；规范保证结构确定性。
10. `documents` 与 `assets` 两个数组均必填（可为空数组），避免"缺省"歧义。
11. 校验分两级：`readable`（结构合法）与 `canonical`（确定性生产配置）；`check --canonical` 叠加，`pack` 始终产出 canonical。
12. `check` 聚合全部错误，仅在清单无法解析时短路；错误顺序固定。
13. zip64 与 > 4 GiB / > 65,534（含 manifest）条目在 v0.1 拒绝，v0.2 再议。
14. `pack` 永不修改输入目录；封条只写入归档内 manifest 副本。
15. v0.1 正式平台为 Linux；非 UTF-8 / 非 NFC 文件名直接拒绝，不自动重命名。
16. 单仓开发，v0.1 发布时拆分为 `mdz-org/spec` + `mdz-org/rust`。
17. 分层许可：规范文本 CC-BY-4.0，schema 与向量 Apache-2.0，代码 MIT OR Apache-2.0。
18. 符合性向量随规范仓库发布；实现通过 `MDZ_SPEC_DIR` 定位并按 spec tag 固定。
