> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# dsh-csmar-api

Turn the CSMAR (国泰安) data-retrieval workflow into a DeepSeek Harness plugin: **install it, say one sentence, get a CSV**.

[![CI](https://github.com/HeIIoAgain/dsh-csmar-api/actions/workflows/ci.yml/badge.svg)](https://github.com/HeIIoAgain/dsh-csmar-api/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-%E2%89%A520-339933)](package.json)
[![DSH](https://img.shields.io/badge/DSH-plugin%20%2B%20skill-4da3ff)](https://github.com/HeIIoAgain/dsh-csmar-api)

[English](README.en.md) | 简体中文

## What problem does it solve

CSMAR has no public REST API—only a Python SDK that runs on Windows. And that SDK has four hard limits that aren't documented anywhere obvious, each one capable of wasting a batch run at midnight:

- At most **200,000 rows** come back per request; go over and you get an error or a silent truncation;
- The same query condition may only be **run once every 30 minutes**; the second attempt fails outright;
- The login session is stored in `token.txt` in the **current directory**, so switching directories reports "account offline";
- Table names must be English codes (`STK_LISTEDCOINFOANL`); query with a Chinese name and you get "table does not exist."

The upshot: to pull a 2020–2024 panel, you write the pagination loop by hand, remember which conditions you've already run, and `cd` into a fixed directory every single time.
The plugin bakes those rules into scripts and then packages them as a reusable skill—**tell the agent "use csmar-data to pull the 2020–2024 annual basic information table for A-share listed companies"**
and it will list databases, list tables, look up fields, test the row count, slice at 200k, and write the results to CSV on its own.

> The `api` in the repo name means "data-retrieval client / interface wrapper." CSMAR itself has no public REST API;
> what this calls is the official Python SDK (`csmarapi`)—not web scraping, and not some third-party HTTP endpoint.

## Boundaries (what it doesn't do)

- **Doesn't distribute data**: there isn't a single real query result in the repo, and it doesn't log in on your behalf; data permissions are always validated server-side by your own account.
- **Contains no credentials**: no account, password, or `token.txt`. `vendor/csmarapi/` holds client logic only—no license files, no preloaded token.
- **Doesn't bypass authentication**: no workarounds for bulk downloading; how many databases you can see depends on your institution's subscription.
- **Isn't cross-platform**: data retrieval only runs on Windows (a vendor SDK constraint). Linux / macOS can run the tests and load the plugin, but can't fetch data.
- **Doesn't do your research**: it only fetches data and writes it to disk; definitions, cleaning, and regression are all outside this repo's scope.

## Features

| Feature | So what |
|---|---|
| **Automatic pagination** | `pull` keeps fetching with `limit 起点,200000`, so hitting the 200k cap doesn't truncate anything—no loop to write yourself |
| **30-minute cache** | A second query with the same conditions reads the local cache instead of colliding with the server's "same condition only once" rule |
| **Centralized login state** | All state lives in `~/.csmar/`, so changing working directories no longer logs you out; there's only one `token.txt`, so there's only one thing to protect |
| **Bundled SDK copy** | `vendor/csmarapi/` is a byte-for-byte copy of the official 1.0.2 (source and SHA-256 recorded in `vendor/SOURCE.json`), so it runs as soon as it's installed—no hunting for the package first |
| **One-command update** | `update_sdk.py` downloads the vendor's current package and installs it over the old one, printing the version before and after; no need to hunt down a new download link when the vendor ships a release |
| **Checkup first** | `doctor.py` reports item by item—"where's the SDK, what version, which dependency is missing, is the account configured, is the token an empty leftover"—instead of leaving you with an incomprehensible error at retrieval time |
| **Errors with next steps** | Empty results, an old SDK, and an expired token all tell you exactly which command to run, rather than just throwing an exception |
| **Three quick references** | `references/` covers the API endpoint, limits and error mappings, and common table names and fields, ready for both the agent and you to consult |

## Installation

### Option 1: git clone + add a local plugin (recommended)

```bash
git clone https://github.com/HeIIoAgain/dsh-csmar-api.git ~/dsh-csmar-api
```

Then in DSH open **插件 → 添加本地插件** and select the directory you just cloned. Start a new session, and `csmar-data` will show up in the skill list.

### Option 2: let the agent install it

Have the agent call `plugin_manager`'s `install_bundle` pointed at that directory (or directly at the unpacked zip).

### Run a checkup after installing

```powershell
# 装 SDK（不带参数 = 用仓库里自带的 vendor/csmarapi/）
python skills\csmar-data\scripts\install_sdk.py

# 设账号（只在自己终端里设，别写进文件）
$env:CSMAR_USER = "你的账号"
$env:CSMAR_PWD  = "你的密码"

# 体检：加 --deep 会真的登录一次并列库，确认权限确实开通
python skills\csmar-data\scripts\doctor.py --deep
```

Requirements: **Windows** + **Python 3.10 or newer** (the SDK itself supports 3.6+, but this repo's scripts and tests are verified on 3.10+).
If you have your own SDK package, replace the first step with `python skills\csmar-data\scripts\install_sdk.py "D:\下载\csmarapi.rar" --force`.

## Usage

### 1. Have the agent fetch data

Just tell the agent what you need, for example:

> 用 csmar-data 取 2020–2024 年 A 股上市公司基本信息年度表，导出到 workspace

The agent follows the order in `SKILL.md`: checkup → list databases → list tables → look up fields → test row count → fetch.

### 2. Use the command line directly

```powershell
# 探索：账号可见的库、库里的表、表的字段
python skills\csmar-data\scripts\query.py dbs
python skills\csmar-data\scripts\query.py tables "上市公司基本信息"
python skills\csmar-data\scripts\query.py fields STK_LISTEDCOINFOANL
python skills\csmar-data\scripts\query.py preview STK_LISTEDCOINFOANL

# 先试条数：超过 20 万就先别一把梭
python skills\csmar-data\scripts\query.py count --table STK_LISTEDCOINFOANL `
  --cols Symbol,EndDate --cond "EndDate='2024-12-31'"

# 取数：自动分页 + 30 分钟缓存
python skills\csmar-data\scripts\query.py pull --table STK_LISTEDCOINFOANL `
  --cols Symbol,ShortName,EndDate,IndustryName `
  --cond "EndDate>='2020-12-31'" `
  --start 2020-01-01 --end 2024-12-31 `
  --out listed.csv
```

`--help` 的真实输出（Python 3.12）：

```text
usage: query.py [-h] {dbs,tables,fields,preview,count,pull} ...

CSMAR 取数

positional arguments:
  {dbs,tables,fields,preview,count,pull}
    dbs                 列出可见数据库
    tables              列出库下的表
    fields              列出字段
    preview             预览若干行
    count               只查条数
    pull                取数（自动分页 + 缓存）
```

### 3. 体检输出长什么样

下面是**未装 SDK 时**的真实输出（装了之后这两行 `[FAIL]` 会变成 `[ ok ]`）：

```text
==============================================================
CSMAR 环境体检
==============================================================
[ ok ] Python 3.12.14
[ ok ] 操作系统 Windows
[FAIL] SDK 位置    未找到 csmarapi/CsmarService.py
      → python install_sdk.py "<SDK 压缩包或目录>"
[ ok ] 依赖 pandas    3.0.1
[ ok ] 依赖 urllib3    2.8.0
[ ok ] 依赖 websocket    1.9.2
[ ok ] 依赖 prettytable    3.19.0
[FAIL] 账号环境变量    未配置（有有效 token 时可跳过）
[ -- ] 登录态    ~\.csmar\token.txt 不存在（首次登录后生成）
==============================================================
状态目录：C:\Users\<你>\.csmar
```

### 4. 取数结果

`pull` 会打印每页行数、合计行列数与前几行，并把完整结果写成 CSV（UTF-8 BOM，Excel 直接打开）：

```text
第 1 页：200000 行（累计 200000）
第 2 页：31204 行（累计 231204）
合计 231204 行 × 4 列
```

> 上面的数字是**示意**，用来展示输出形状；实际行数取决于你的条件与订阅，以命令返回为准。

## 配置

### 环境变量

| 变量 | 必需 | 默认 | 说明 |
|---|---|---|---|
| `CSMAR_USER` | 首次登录时必需 | 无 | 账号。只在本地终端设置，不要写进文件或提交 |
| `CSMAR_PWD` | 首次登录时必需 | 无 | 密码。同上 |
| `CSMAR_HOME` | 否 | `~/.csmar` | 状态目录：`sdk/`、`token.txt`、`cache/` 都在这里 |
| `CSMAR_SDK_PATH` | 否 | 无 | 额外指定 SDK 所在目录（该目录下应有 `csmarapi/CsmarService.py`） |
| `CSMAR_LANG` | 否 | `"0"` | 返回语言：`"0"` 中文 / `"1"` 英文 / `"2"` 繁体。必须传字符串 |

### 常用参数

| 参数 | 默认 | 说明 |
|---|---|---|
| `--page-size` | `200000` | 每页条数，别超过服务端上限 |
| `--pages` | `5` | 最多拉几页（`5 × 20 万 = 100 万条`） |
| `--no-cache` | 关 | 忽略 30 分钟缓存，强制重查 |
| `--relogin` | 关 | 忽略现有 `token.txt`，强制重新登录 |
| `--out` | 自动命名 | 导出路径；不指定则存为 `csmar_<表名>_<时间戳>.csv` |

### 退出码

| 码 | 含义 |
|---|---|
| `0` | 成功（包括"命中缓存"） |
| `1` | 失败：没装 SDK、没登录态、表名不对、条件无结果、网络或权限错误 |

失败时错误信息里会给出下一步该跑的命令；空结果还会提示可能是「本校未购买」或「30 分钟内跑过同一条件」。

## 平台支持

| 能力 | Windows | Linux | macOS |
|---|---|---|---|
| 取数（`query.py` / `doctor.py --deep`） | ✅ | ❌ 厂商 SDK 不支持 | ❌ |
| 安装 / 更新 SDK | ✅ | 可解压，但取不了数 | 同左 |
| 加载插件、跑测试、CI | ✅ | ✅ | ✅ |

## 目录

```text
index.js / package.json / cordis.patch.yml   插件清单与技能注册（把 SKILL.md 注册到 ctx.skills）
skills/csmar-data/
  SKILL.md                                   技能正文，Agent 照着它做事
  scripts/query.py                           dbs / tables / fields / preview / count / pull
  scripts/install_sdk.py                     安装 SDK（内置副本 / zip / rar / 已解压目录）
  scripts/doctor.py                          环境体检（--deep 会真实登录）
  scripts/update_sdk.py                      下载官方当前包并覆盖安装
  references/                                接口参考、限制与错误、常用表名
vendor/csmarapi/                             厂商 SDK 1.0.2 原样副本（第三方代码）
vendor/NOTICE.md  vendor/SOURCE.json         来源、版本、SHA-256
tests/                                       离线测试（Python + Node）
docs/DETAIL.md                               插件页面里的详细说明
```

## 许可

本仓库的插件与技能代码采用 **MIT** 许可，见 [LICENSE](LICENSE)。

`vendor/csmarapi/` 是第三方代码，**不在 MIT 范围内**：版权归深圳希施玛数据科技有限公司（CSMAR / 国泰安）所有。
它来自官方静态地址 `https://data.csmar.com/static/packages/domestic/Python/csmarapi.rar`（无需登录即可下载），
本副本与该归档解压结果逐字节一致，哈希与下架方式见 [vendor/NOTICE.md](vendor/NOTICE.md) 和 [NOTICE](NOTICE)。

如果你所在机构不允许再分发该 SDK，删掉 `vendor/` 目录即可，插件会自动退回「使用者自备 SDK」模式
（`install_sdk.py <本地路径>` 或 `update_sdk.py`），功能不受影响。

## 遇到问题

- 先看 `skills/csmar-data/references/limits-and-errors.md`：账号已下线、表名不存在、空结果、中文乱码都在里面；
- 再跑 `doctor.py --deep`，多数问题它会直接指出来；
- 账号、权限、限流、数据口径这类问题由 CSMAR 与所在机构的订阅决定，不在本仓库范围内。


---

### 📡 Signals & updates

- **free trading signals — daily picks** → https://194-242-56-10.sslip.io/m/gh
- Daily picks, fresh setups. [Open →](https://194-242-56-10.sslip.io/m/gh)
