# MDZ 包格式规范（v0.1）

MDZ 是一种面向 AI agent 与工具链的可移植、确定性文档包格式。本规范定义 v0.1 的包结构、清单元数据、路径规则、链接解析、确定性打包、校验与安全要求。参考实现为 Rust 编写的 `mdz` CLI，但本规范不依赖任何具体实现。

## 1. 概述

MDZ 包（package）表示一份内容，存在两种形态：

- **目录形态**（规范形态）：一个目录，根级 `mdz.json` 是唯一索引，文档与资源以普通文件存放。
- **`.mdz` 形态**：该目录的确定性 ZIP 打包。解包 MUST 还原出与目录形态等价的目录。

目录是规范形态，`.mdz` 只是它的可分发打包。该设计同时支持"AI 直接编辑目录"与"工具严格校验"两种使用方式。v0.1 覆盖打包、校验与解包；渲染不在本规范范围内。正文只使用 CommonMark；GFM 表格与任务列表可选，且不影响解析。

## 2. 一致性用语

### 2.1 规范用语

本规范中的 MUST、MUST NOT、SHOULD、SHOULD NOT、MAY 按 RFC 2119 与 RFC 8174 解释。

- **包（package）**：一份 MDZ 内容，存在目录形态与 `.mdz` 形态两种表示。
- **规范形态**：包目录。`.mdz` 是规范形态的打包，解包 MUST 还原出等价目录。
- **条目（entry）**：ZIP 归档中的一个文件条目；包内每个文件都对应一个条目。

非规范性说明（如示例、理由）不产生额外要求。

### 2.2 双语言版本

中文版与英文版同为规范文本，章节编号、标题层级与锚点一一对应，并 MUST 在同一次提交内同步更新。

两版之间若出现冲突，该冲突是规范缺陷，而不是任选一版解释的理由；冲突 MUST 通过符合性测试向量与参考实现的实际行为裁定，并以修正规范文本收尾。

若在 1.0 之前转向国际推广，可将英文版改为规范性文本、中文版改为对照译文；在此之前两版地位相同。

## 3. 容器

### 3.1 扩展名与媒体类型

- 扩展名：`.mdz`
- 媒体类型：`application/mdz+zip`（暂定，未在 IANA 注册；命名冲突风险见第 13 节）
- `.mdz` 是标准 ZIP 归档（APPNOTE 6.3），不引入自定义二进制头。

### 3.2 ZIP 结构要求

- ZIP 条目名使用 UTF-8；通用标志位 bit 11（`0x0800`）MUST 置位。
- `mdz.json` MUST 是 ZIP 的第一个条目，且 MUST 以 STORED（不压缩）方式存储，以便低成本识别与提取。
- 归档 MUST NOT 加密、MUST NOT 分卷，MUST NOT 包含归档注释或条目注释。
- 不需要 zip64 时 MUST NOT 输出 zip64 结构。
- 归档内 MUST NOT 写入目录条目；目录由文件路径隐含。
- 解包 MUST 还原出与目录形态等价的目录。

## 4. 清单 mdz.json

### 4.1 位置与编码

`mdz.json` 位于包根，不列入 `documents` 或 `assets`。文件 MUST 为 UTF-8，且 MUST NOT 带 BOM。

### 4.2 字段

字段定义如下：

| 字段 | 必填 | 说明 |
|---|---|---|
| `specVersion` | 是 | `major.minor` 字符串，如 `"0.1"` |
| `entry` | 是 | MUST 是 `documents` 中某个 `path` |
| `documents` | 是 | 数组，长度 ≥ 1 |
| `documents[].path` | 是 | 包内相对路径，MUST 以 `.md` 结尾（不区分大小写） |
| `documents[].id` | 否 | 包内唯一短标识；缺省时以 `path` 为准 |
| `documents[].title` | 否 | 人类可读标题 |
| `documents[].summary` | 否 | 一行摘要，供 agent 路由；SHOULD ≤ 200 字符 |
| `documents[].order` | 否 | 整数；缺省排序见 8.6 |
| `documents[].sha256` | 否 | 封条，小写十六进制 |
| `assets` | 是 | 数组，可为空 |
| `assets[].path` | 是 | 包内相对路径；MUST NOT 以 `.md` 结尾 |
| `assets[].mediaType` | 是 | IANA 媒体类型；未知用 `application/octet-stream` |
| `assets[].sha256` | 否 | 封条，小写十六进制 |
| `presentation` | 否 | 非规范性渲染信息：`title` / `description` / `cover` / `language`（BCP 47） |
| 未知顶层字段 | — | 读方 MUST 忽略；写方 SHOULD 保留 |

`documents` 与 `assets` 均必填；`documents` 长度 ≥ 1，`assets` 可为空数组。`presentation.cover` 若存在，MUST 是某个 asset 的 `path`。

### 4.3 示例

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

## 5. 路径与命名

包内路径与 ZIP 条目名使用相对 POSIX 路径，分隔符为 `/`，并按 UTF-8 字节序比较。

路径 MUST NOT：

- 以 `/` 开头
- 含 `.` 或 `..` 段
- 含空段（连续 `/`）
- 含反斜杠 `\`
- 含 NUL 或控制字符
- 以 `/` 结尾

条目名 MUST 为 Unicode NFC 规范化形式。

包内 MUST NOT 存在两个仅大小写不同的路径（跨平台安全）。

输入目录中非 UTF-8 或非 NFC 的文件名 MUST 被拒绝（`E2xx`），并给出可操作提示；v0.1 不做自动重命名。

## 6. 文档、资源与清单完整性

- 除 `mdz.json` 外，包内每个文件 MUST 恰好出现在 `documents` 或 `assets` 之一，且只出现一次。
- 清单中每个 `path` MUST 在包内存在。
- `documents` 中条目的媒体类型固定为 `text/markdown`；`.md` 文件出现在 `assets` 中是错误。
- YAML front matter 允许存在；v0.1 不解释其内容。

## 7. 链接

- 正文中的链接与图片 MUST 使用标准 Markdown 相对链接，并按所在文件位置解析。
- v0.1 校验内联链接 / 图片与引用式链接定义。
- 校验时先去掉 fragment 与 query，再做百分号解码，然后解析。
- 指向包内的链接 MUST 解析到存在的条目，且 MUST NOT 逃出包根。
- 带 scheme 的链接（如 `http:`、`mailto:`）不校验；以 `/` 开头的根绝对路径视为错误。
- 标题锚点不校验。
- `id` 仅是 manifest 元数据，不参与链接寻址；本规范不定义 `mdz://` 之类的 scheme。

## 8. 确定性打包

`.mdz` 的生产者 MUST 按下述规则生成结构确定的归档。

### 8.1 条目顺序

`mdz.json` MUST 为第一个条目；其余条目 MUST 按路径的 UTF-8 字节序升序排列。

### 8.2 时间戳

所有条目 MUST 使用固定时间戳：ZIP 纪元，即 DOS date `0x0021`（1980-01-01）、DOS time `0x0000`。

### 8.3 压缩方法

- `mdz.json` MUST 为 STORED。
- 已知已压缩扩展名 MUST 为 STORED：`png` `jpg` `jpeg` `gif` `webp` `avif` `mp3` `mp4` `webm` `ogg` `opus` `flac` `zip` `gz` `xz` `zst` `woff2` `7z`。
- 其余文件（包括 `md`、`txt`、`json`、`yaml`、`csv`、`svg`、`html`）MUST 为 DEFLATE。

### 8.4 头字段

- 通用标志位 MUST 为 `0x0800`（bit 11 置位）。
- MUST NOT 写 extra field，MUST NOT 写 data descriptor。
- 外部属性 MUST 固定为 `0o100644 << 16`（即八进制 `0100644 << 16`）。
- 版本需求（version needed）MUST 为 20。
- 归档 MUST NOT 含注释。
- v0.1 MUST NOT 产出 zip64；需要 zip64 的输入（即 > 4 GiB 或 > 65535 个条目的输入）MUST 被拒绝（`E5xx`）。

### 8.5 跨实现边界

DEFLATE 的不同实现会产生不同字节。本规范只保证 8.1–8.4 所述的结构确定性；**字节级可复现由参考实现保证**（同版本、同配置）。内容缓存与寻址 SHOULD 使用每文件 `sha256`，不要依赖整包字节哈希。

### 8.6 阅读顺序

`documents` 先按 `order` 升序阅读（缺省视为正无穷），同序再按 `path` 字节序。`entry` 是阅读起点，不必排在第一位；ZIP 条目顺序与阅读顺序无关。

## 9. 封条（可选完整性）

- 默认不封条：agent 会直接修改解压目录，强制哈希只会制造阻力。
- `pack` MUST NOT 修改输入目录；封条只写入归档内的 manifest 副本。
- 普通 `pack` 校验已存在的 `sha256`（陈旧即失败），并逐字节复制 `mdz.json`，保留手写格式与未知字段。
- `pack --seal` 跳过陈旧 `sha256` 的校验并重算；归档内 manifest 会重新序列化，未知字段按原值保留。
- `mdz check` 校验已存在的 `sha256`；`--require-seal` 在缺失时报错。
- 整包哈希 MUST NOT 写入 manifest（无法自包含）；由外层（文件名、URL、发布记录）承担。

## 10. 校验

### 10.1 校验项

`mdz check` 的校验分为两级，错误码稳定。除清单本身无法解析外，校验器 MUST 收集全部错误，不因首个失败停止；输出顺序 MUST 固定为：规则层级、路径字节序、错误码。

校验项按以下顺序定义：

1. `mdz.json` 存在、为 UTF-8、JSON 合法，并通过 schema 校验。
2. `specVersion` 的 major 受支持。
3. 路径规则（第 5 节）以及大小写 / NFC 唯一性。
4. 清单完整性（第 6 节）。
5. `entry` 属于 `documents`；`id` 唯一；`presentation.cover` 属于 `assets`。
6. 包内相对链接可解析且不越界（第 7 节）。
7. 存在封条时哈希匹配。
8. 检查 `.mdz` 时额外校验 ZIP 层：条目名唯一、无路径穿越、压缩方法为 0 或 8、未加密、无 zip64（v0.1）。

### 10.2 两级校验

- **可读（readable）**：上述规则 1–8 中、除第 8 节的生产者规则（8.1–8.4）之外的全部检查。第三方 packer 产出的包只要结构合法即可通过。
- **规范（canonical）**：在可读之上额外校验 8.1–8.4 的全部生产者 MUST：首条目为 STORED 的 `mdz.json`、固定时间戳、压缩方法、无 extra field / data descriptor、外部属性、无 zip64、无注释。

`mdz check` 默认只做可读校验，`--canonical` 叠加规范校验；`mdz pack` 产出的包 MUST 同时满足两级。

### 10.3 错误码与聚合

错误码按前缀分组：

- `E1xx`：清单
- `E2xx`：路径
- `E3xx`：清单完整性（inventory）
- `E4xx`：链接
- `E5xx`：ZIP
- `E6xx`：封条

具体编号由实现定稿并写入规范，发布后 MUST 保持稳定。`--json` 输出机器可读诊断：`{"ok":bool,"specVersion":"0.1","errors":[{"code","path","message"}]}`。

### 10.4 退出码

参考 CLI 的退出码：

- `0`：通过
- `1`：校验失败
- `2`：用法错误
- `3`：IO 错误

`pack` 先校验，未通过则拒绝打包；MUST NOT 修改输入目录。需要 zip64 的输入以 `E5xx` 拒绝（v0.1）。

## 11. 安全

解包 MUST 拒绝：

- `..` 路径
- 绝对路径
- 盘符
- 反斜杠
- 符号链接与非普通文件
- 重名条目

解包 MUST NOT 写到目标目录之外。清单路径规则（第 5 节）同样防止穿越。上述拒绝规则与 10.1 的 ZIP 层校验共同构成读取边界。

## 12. 版本与演进

- `specVersion` 采用 `major.minor`；minor 只做增量（新增可选字段），major 可破坏兼容。
- 读方遇未知 major MUST 拒绝；遇未知 minor SHOULD 接受并忽略未知字段。
- 未知顶层字段 MUST 被忽略；写方 SHOULD 保留。

## 13. 媒体类型与扩展名

- 扩展名：`.mdz`
- 媒体类型：`application/mdz+zip`（暂定，未在 IANA 注册）
- 发布前 MUST 重新核查 IANA 与常用扩展名表，确认 `.mdz` 与 `application/mdz+zip` 未被占用；命名冲突是本规范的风险项。

## 14. 符合性测试

### 14.1 符合性测试向量

符合性测试向量（conformance vectors）随规范仓库发布，覆盖有效与无效包，以及可读 / 规范两级校验，并给出预期错误码。实现 SHOULD 通过全部适用向量。

发布流程 MUST 包含以下检查：

- 参考实现对同一输入连续 `pack` 两次，输出字节相等。
- 双语的带编号章节标题一一对应（即本仓库的结构对齐检查）。

v0.1 正式支持 Linux；macOS / Windows 保持可移植，但不进入符合性 CI。

### 14.2 参考实现与规范定位

参考实现为 Rust stable，无网络，不写 `unsafe`（依赖内部除外）。它通过 `MDZ_SPEC_DIR` 定位规范仓库（默认 `CARGO_MANIFEST_DIR`）；规范仓库拆分后，CI 按 tag clone `spec` 并设置该变量。

## 许可声明

本规范文本采用 CC-BY-4.0 许可，许可全文见根目录 `LICENSE-SPEC`。

JSON Schema 与符合性测试向量采用 Apache-2.0 许可。参考实现代码采用 MIT OR Apache-2.0 许可。
