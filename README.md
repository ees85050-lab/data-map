# data-map

[English](README.en.md)

给一台机器上的数据文件（JSON、JSONL）自动生成一页目录：每个文件是谁写的、一行记的是什么、还在不在更新、里面的时间该怎么读。给人看，也给 AI Agent 看。

生成出来的页有这样一张总表，下面再逐个文件细说（数据是编的，[整页在这里](examples/homelab/datamap.md)）：

| 名字 | 路径 | 新不新鲜 | 大小 |
|---|---|---|---|
| Weather station | data/weather/readings.jsonl | ✓ 4 min ago | 12 rows, 610B |
| To-do export | data/todo/export.json | ✗ 3 d ago | 660B |
| To-do export errors | data/todo/export-errors.jsonl | not created yet | — |

整个工具是一个 Python 脚本，只用标准库。

## 解决什么问题

我的机器上有几个 AI Agent 和一批定时任务，数据都写成 JSONL 文件。文件一多，三件事反复出现：

- **每开一个新会话，Agent 都把这些文件重新翻一遍。** 哪个文件记的是什么、还有没有程序在写，它得一个个打开看，费额度，有时候还会猜错。
- **时间读错了不报错。** 每个程序写时间的格式不一样。用 DuckDB 查的时候，有的会被换算成 UTC、原来的时区丢掉，有的会被当成文字。照着列名直接查，结果可能差几个小时，而且没有任何提示。
- **手写的说明很快就不准了。** 文件挪了位置，多了新的，旧的停了，说明还是一个月前的样子。

## 怎么做的

一页目录分成两半：

1. **人写的那一半**放在一份种子文件里（[例子](examples/homelab/datamap-seed.md)），一个数据文件一行：谁写的、一行记的是什么、谁在读、多久没更新算不正常、有什么坑。
2. **机器量的那一半**每次运行都重新量：文件在不在、最后什么时候更新、有多少行、时间是什么格式、在 DuckDB 里怎么写才读得对。

然后**对账**：盘上有、种子里没登记的文件，和种子里登记了、盘上找不到的文件，都会在页末点名，`datamap --check` 同时返回 1。接进定时任务以后，目录落后了自己会报出来。

## 几个取舍

- **不搬数据。** 文件留在原来的地方，要查就用 DuckDB 直接读。多一个数据库，就多一份要同步的东西。
- **能量出来的就不让人写。** 手写的只留机器量不出来的那几样，写得越少，过期的越少。
- **给 Agent 留一句指路，不把整页塞给它。** 我在同一台机器上拿另一页文档试过，次数不多：只留一句「要查这个，看那一页」，需要的 6 次它都自己去读了，不需要的 3 次都没读；把整页塞进每个会话的开头，花费是前一种的两倍以上。
- **有的文件本来就不一定存在。** 只有出了事才会有的文件，比如错误日志，单独标成 `optional`。要是天天报缺，真缺的那次就没人看了。

## 怎么用

先用编的数据跑一遍：

```sh
git clone https://github.com/ees85050-lab/data-map.git
cd data-map/examples/homelab
./demo.sh
```

用在自己的机器上：把 `datamap` 放进 PATH，照着例子写一份 `datamap-seed.md`，然后：

| 命令 | 做什么 |
|---|---|
| `datamap --check` | 只对账，列出没登记的和找不到的，有就返回 1 |
| `datamap --write` | 生成 `datamap.md` |
| `datamap --sql` | 把种子里写的示例查询逐条跑一遍，看还能不能用 |
| `datamap` | 把整页打印出来，不写文件 |

最后给 Agent 留一句指路，比如在 CLAUDE.md 里写：「这台机器上有哪些数据、怎么查：看 datamap.md」。

种子每一栏怎么填、各种时间格式在 DuckDB 里该怎么写、有哪些环境变量，在[英文说明](README.en.md)里。

## 限制

- 行数只数 JSONL 的，时间格式认 JSONL 和 JSON；别的文件只能看在不在、多大、多久没更新。
- 新不新鲜看的是文件的修改时间，不看最后一行记的时间。
- 只在 Linux 上测过。
- 数据本来就在数据库或数仓里的，用那边自带的目录更合适。要管权限、血缘的，看 [DataHub](https://github.com/datahub-project/datahub)、[OpenMetadata](https://github.com/open-metadata/OpenMetadata) 这类。

## 许可

MIT
