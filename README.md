# frida-dump-dex

Frida 脚本，从运行中的 Android 进程内存里把已加载的 DEX 提取出来。

适用于加壳 App 在运行时解密后 dex 只存在于内存、磁盘上找不到原文件的场景。

## 原理

DEX 文件头是固定的：偏移 0 是 `dex\n`，偏移 4-7 是版本号（`035\0` / `037\0` / `038\0` / `039\0` / `040\0`）。

扫描流程：

1. `Process.enumerateRanges('r--')` 遍历所有只读内存段
2. `Memory.scanSync` 匹配 `64 65 78 0a 30 ?? ?? 00`
3. 排除来自 `/data/dalvik-cache/`、`/system/` 的命中 —— 这些是磁盘上本来就有的，不用 dump
4. 校验：读 `header_size`（偏移 `0x3C`）是否等于 `0x70`，或者走 `map_list`（偏移 `0x34`）做完整性验证

## 两种 dump 尺寸

| 模式 | 大小算法 | 适用 |
|---|---|---|
| 精确 | `map_list` 末尾 − dex 起点 | 正常样本 |
| Deep | 整个内存段剩余 | `map_list` 被改过、精确值不可信的加壳样本 |

`switchmode(true / false)` 切换，默认开 Deep。

Deep 模式会额外扫一遍 `70 00 00 00` —— 这是 `header_size` 字段的常见取值。用它反推 `dex_base = match - 0x3C`，可以找到那些头部 magic 已经被破坏、扫 `dex\n` 找不到的块。

`map_list` 的验证逻辑在 `verify_by_maps()` 里：遍历 `map_item`，找 `type == 4096`（`TYPE_MAP_LIST`）的那一项，比对它的 `offset` 和头部记录的 `maps_offset` 是否一致。一致才认为这是完整的 dex。

## 输出

```
/storage/emulated/0/DUMP/<地址>.<大小>.dex
```

文件名带地址和大小，同一次运行抓到多个版本时可以对照。

## 用法

```bash
frida -U -f <包名> -l dump_dex.js --no-pause
```

脚本在 `setTimeout(..., 2000)` 后自动跑一次 —— 给壳留出解密时间。要抓二次解密的话，把这段改成定时轮询。

## 几个坑

- `Memory.protect(addr, size, 'rwx')` 是必需的。有些段是 `r--`，不改保护属性读出来是空的。
- 每个 `scanSync` 都包在 `try/catch` 里。加壳样本经常有非法段，一条访问违例不该让整轮扫描中断。
- `enumerateRanges('r--')` 只列只读段，但 dex 有时落在 `rw-` 段（还没 mprotect 回去），需要的话改成 `enumerateRanges('r--', 'rw-')`。
- 打出来的 dex 可能被壳改过头部字段（`checksum` / `signature` / `file_size`）。反编译前先过一遍 `baksmali` 或者 `jadx` 的容错模式，实在不行手工修 header。
