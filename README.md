# 压缩归档在线换字典与表示退役

`examples/` 保存合成设备清册、二进制样本和两次各自从清册起步的记录。文件内容通过同名 `.bin` 样本给出，清册的 `payloads` 提供这些样本文件的实际长度和 SHA-256，可区分原件字节与不同的设备传输记录。

## 本地资料约定

`examples/catalog.json` 的 `inventory` 为已知设备、数据和合同。事件采用 JSON Lines，`time` 是到达记录端的时钟，同一时刻保持行顺序，`kind` 区分来源。字节位置从零起，起止范围左闭右开。操作请求、受理和实际设备结果是不同的来源事实。

每个压缩段用 Python zlib 的字典参数独立编码，segments 的 digest 为原始段 SHA-256，区间按字节计。logical 指向初始未压缩的原稿，用于核验格式，原稿不属于模拟归档盘的占量。压缩盘占量按字典与段的实际文件长度计，write_reserve 留给在线写入。device_limit 的 delta 是模拟盘上限变化。choose_prior 是尝试切回的维护请求，dictionary_fault 表示指定字典已无法作为解码证据。

## 检查及浏览

使用 Python 3.11 和标准库，在项目根目录运行。

```sh
python3 fixture_io.py examples/shift.jsonl
python3 fixture_io.py examples/comparison.jsonl
python3 -m unittest discover -s tests -v
```

读取工具检查样本完整性并原样显示对应事件。加 `--kind` 可只看一种记录。
