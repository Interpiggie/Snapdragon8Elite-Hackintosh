# 恢复原厂单安卓分区教程（免 9008）

本教程用于在不进入 9008（EDL）、不重新下载完整原厂线刷包的前提下，将已经划分了自定义分区（macOS / Linux / Windows / ESP 等）的小米平板 8 Pro（`piano`）安全恢复为**满容量原厂单安卓分区布局**。

> [!CAUTION]
> **操作前必读**
> 1. 恢复过程中执行 `fastboot -w` 会**清空 `userdata` 全部个人数据**，请提前备份照片、文档、聊天记录等重要资料。
> 2. **绝不盲抄本文或他人示例中的分区号**——每位用户的自定义分区数量与编号各不相同，必须以本机 `sgdisk -p /dev/sda` 的实时输出为准。
> 3. **严禁删除、改动或格式化原厂分区 `1..33` 以及 `super`、`persist`、`modemst*`、`fsg`、`abl` 等关键分区**。一旦误删，将导致丢失基带/校准或无法正常开机。
> 4. 操作前请保持电量 **≥ 50%**，并准备好本机原厂 HyperOS 的 `boot.img` 备份（或确认另一 `boot` 槽位仍为未修改的原厂 HyperOS `boot`）。

---

## 适用范围

- 已在小米平板 8 Pro 上通过自定义 GPT 分区安装 macOS / Linux / Windows 等多系统，希望无损退回原厂单安卓（HyperOS）分区布局。
- 希望免 9008、免重新下载数 GB 的完整原厂线刷包。
- 适配任意自定义分区顺序与数量（只清理 `userdata` 之后新增的自定义分区）。

---

## 第 1 步：进入 Linux / Recovery 终端并备份当前 GPT

1. 启动到平板上的 **Linux 环境** 或支持 `sgdisk` 的 **Recovery 终端**（通过 USB/串口或外接键盘操作，使用 root 权限）。
2. 先将当前 GPT 分区表备份到安全位置（建议同时拷回电脑一份）：

   ```bash
   sudo sgdisk -b /tmp/gpt-backup-$(date +%Y%m%d-%H%M%S).bin /dev/sda
   ```

3. 打印并完整记录本机真实分区表：

   ```bash
   sudo sgdisk -p /dev/sda
   ```

4. 在输出中**重点抄录以下 4 项**（后面第 2 步严格按本机真实值填写）：
   - `userdata` 的真实分区号（通常为 **`34`**，即 `/dev/sda34`，**请务必现场核对**）。
   - `userdata` 的**原起始扇区（Start sector）**。
   - `userdata` 的**原分区名（Name）**（通常为 `userdata`）。
   - `userdata` 的**原 GUID 类型码（Code / Type GUID）**（可用 `sudo sgdisk -i <userdata分区号> /dev/sda` 查看 `Partition GUID code`）。
   - 紧跟在 `userdata` **之后**、由你或安装器新增的全部自定义分区号（如 macOS、ESP、Linux、Windows 等）。

   ```bash
   # 把 34 替换为你本机 sgdisk -p 输出的 userdata 实际分区号
   sudo sgdisk -i 34 /dev/sda
   ```

> [!WARNING]
> **二次核对红线**：列出准备删除的分区号清单，逐个确认它们**全部位于 `userdata` 之后**，且名称**不包含** `super`、`persist`、`metadata`、`misc`、`boot_*`、`vendor_boot_*`、`init_boot_*`、`dtbo_*` 等任何原厂分区。确认无误再继续。

---

## 第 2 步：仅删除自定义分区并将 `userdata` 扩容到盘尾

以下示例假设本机 `userdata` 分区号为 `34`，原起始扇区为 `<ORIG_START>`，原分区 GUID 类型为 `<ORIG_TYPE_GUID>`，且 `sgdisk -p /dev/sda` 显示 `35`、`36`、`37` 为新增自定义分区。**请全部替换为你本机第 1 步记录的实际值。**

1. **只删除 `userdata` 之后的自定义分区**（不要碰 `1..33`）：

   ```bash
   # 示例：仅删除本机确认属于自定义多系统的分区号（按实际增减）
   sudo sgdisk -d 37 /dev/sda
   sudo sgdisk -d 36 /dev/sda
   sudo sgdisk -d 35 /dev/sda
   ```

2. **保留原起始扇区、`userdata` 分区名与原 GUID 类型，将其扩容到盘尾（`0`）**：

   ```bash
   # 仅重建 userdata 表项：保留原起始扇区 <ORIG_START>，结束扇区填 0 表示盘尾最大可用空间
   sudo sgdisk -d 34 /dev/sda
   sudo sgdisk -n 34:<ORIG_START>:0 /dev/sda
   sudo sgdisk -c 34:userdata /dev/sda
   sudo sgdisk -t 34:<ORIG_TYPE_GUID> /dev/sda
   ```

   > 说明：若 `sgdisk -i 34 /dev/sda` 显示的是 4 位短类型码（如 `0700` 或 `8300`）或完整 GUID（形如 `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`），`-t 34:<ORIG_TYPE_GUID>` 均支持完整 GUID 原样回填；推荐直接传入完整的 `Partition GUID code`，确保与原厂分区表逐字节一致。

3. **校验 GPT 结构与分区边界**：

   ```bash
   sudo sgdisk -v /dev/sda
   sudo sgdisk -p /dev/sda
   ```

   确认输出满足以下全部条件后再重启：
   - `sgdisk -v` 报告无错误（`No problems found`）。
   - 分区 `1..33` 及 `super` 与第 1 步完全一致。
   - `userdata` 的**起始扇区、分区名、GUID 类型**与第 1 步完全一致，且结束扇区已延伸至磁盘末尾可用空间。
   - 不再存在任何多余的自定义分区。

   如发现任何异常，立即用第 1 步备份的 GPT 文件回滚：

   ```bash
   sudo sgdisk -l /tmp/gpt-backup-YYYYMMDD-HHMMSS.bin /dev/sda
   ```

---

## 第 3 步：切回原厂安卓 `boot` 并重建满容量 `userdata`

1. 将平板重启进入 **Fastboot 模式**（关机状态下按住「音量下 + 电源键」）。
2. 查看当前活动槽位：

   ```bash
   fastboot getvar current-slot
   ```

3. **恢复原厂 HyperOS 的 `boot` 镜像**（二选一）：
   - **情况 A（另一槽位仍是未修改的原厂 HyperOS `boot`）**：切换到原厂槽位（以实际槽位 `a` 或 `b` 为准）：

     ```bash
     fastboot set_active a   # 或 b
     ```

   - **情况 B（当前槽位需要刷回提前备份的原厂 `boot.img`）**：

     ```bash
     fastboot flash boot /path/to/stock-boot.img
     ```

   > 若之前还修改过 `vendor_boot` / `init_boot` / `dtbo`，请一并刷回对应的本机原厂备份。

4. **执行 `fastboot -w` 重建满容量加密 `userdata`**：

   ```bash
   fastboot -w
   ```

5. 重启进入原厂 HyperOS：

   ```bash
   fastboot reboot
   ```

   首次启动会重新完成初始化并加密 `userdata`（耗时约 1～3 分钟，属正常现象）。进入桌面后，打开「设置 → 我的设备 → 存储空间」即可确认已恢复为完整原厂容量。

---

## 常见问题

| 现象 | 原因与处理 |
| --- | --- |
| `sgdisk -n` 提示起始扇区冲突或无法分配 | 说明 `userdata` 后面仍有未删除的自定义分区，或起始扇区抄写有误；重新运行 `sgdisk -p /dev/sda` 核对并先删净 `userdata` 之后的分区，必要时用 `sgdisk -l` 回滚备份。 |
| `fastboot -w` 后仍提示存储容量偏小 | 检查 `sgdisk -p /dev/sda` 中 `userdata` 的结束扇区是否已用 `0` 扩至盘尾；若未扩满，重新执行第 2 步并再执行一次 `fastboot -w`。 |
| 重启后卡在 Bootloader / 引导菜单 | 说明当前活动槽位的 `boot` 仍是双启动镜像；回到 Fastboot 切回原厂槽位或刷回提前备份的原厂 `boot.img`。 |
| 进入原厂 HyperOS 后提示数据损坏要求恢复出厂 | 通常是 `userdata` 未完成格式化重建；在 Fastboot 再执行一次 `fastboot -w`（或在原厂 Recovery 选择「清除全部数据」）即可。 |
