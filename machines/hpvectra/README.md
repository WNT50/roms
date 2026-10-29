# HP Vectra 45945A (1985) — system firmware

初代 HP Vectra（model 45945A）的系统 ROM，由两片 32 KB EPROM 按**奇偶交错**组成 64 KB。

| 文件 | 原始 EPROM | 位号 / HP 件号 | 角色 |
|---|---|---|---|
| `vectra45945a_even_1818-3784.bin` | `HP_Vectra_45945A_XU183_1818-3784.bin` | U183 / 1818-3784 | **even（低字节）** |
| `vectra45945a_odd_1818-3785.bin` | `HP_Vectra_45945A_XU191_1818-3785.bin` | U191 / 1818-3785 | **odd（高字节）** |
| `vectra45925_64k_combined.bin` | — | — | 拼装结果（65,536 B），便于校验/反汇编 |

- 版本串：`HP45925 09/01/85 (C)Copyright 1985 Hewlett-Packard Corporation`
- 复位向量 @ `0xFFFF0`：`EA 5B E0 00 F0` → `jmp F000:E05B`
- 8 位校验和：`0x00`
- 拼装方向：**U183 = even、U191 = odd**（反向拼接得不到版权串与正确复位向量）

SHA256：

```
613502c514d29d7a6dda33d818c3b891230554bdc192bbc48ca0e2acc956995f  vectra45925_64k_combined.bin
6f3670e3e0b04dbb35be19be803ce7ddf59a368703abbbb9d4c8329c7839bbe0  vectra45945a_even_1818-3784.bin
1506b1d4e70fa8d0440eff0903afc9ebfd54afd65eb2792baebf3fc69d9530f8  vectra45945a_odd_1818-3785.bin
```

## 来源

VCFed 论坛 thread 78146「HP Vectra 286 45945A」（作者 SpaceDog707，文件日期 2020-09-19），
原帖说明为 "backups of the EPROM BIOS files"。ROM 文件本身按原样保存，仅重命名以标明 even/odd 角色。

## 使用

86Box 侧按 `bios_load_interleaved(fn_even, fn_odd, 0x000F0000, 65536, 0)` 加载
（与 `src/machine/m_at_286.c` 里 IBM AT 的用法一致）。

校验脚本（源码仓库）：`docs/hp-vectra/tools/verify_rom.py`。
