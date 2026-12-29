---
layout: post
title:  "Proxmox 多分頁開啟同一個 Container 時，mc 輸出會出現亂碼"
date:   2026-12-29 22:20:00 +08:00
tags:   [proxmox, minio, mc, lxc, ai-assisted]
---

{% include ai-assisted.html %}

最近在 Proxmox 上操作 MinIO 的 Container  
如果同時開兩個分頁進同一個 Container 的 Console  
再執行 `mc`（MinIO Client）  
輸出就會出現一堆亂碼

<!--more-->

大概會長這樣：

{% include image.html url="/assets/img/2026-12-29/proxmox-mc-garbled.png" %}

可以看到指令下面多了 `^[[2;1R^[[2;1R`  
指令結束後的 prompt 也黏著 `0/0000\1R1R`

後來查了一下，兩個分頁其實接到同一個 Console

Proxmox 的 Container Console 會用 `dtach` 把同一個 session 分享給所有連進來的畫面  
socket 路徑是 `/var/run/dtach/vzctlconsole<CTID>`  
所以兩個分頁看到的是同一條 TTY  
在其中一個分頁打字，另一個分頁也會看到

`mc` 為了偵測終端機背景色，會送出查詢  
流程大概是：
1. 先問背景色（OSC 11）
2. 再問游標位置（`ESC [ 6 n`），當作這次查詢的結尾

終端機正常會回：
- 背景色，例如 `rgb:0000/0000/0000`
- 游標位置，例如 `ESC [ 2 ; 1 R`

問題是兩個分頁的 xterm.js 都會各自回答  
同一條 TTY 就收到兩組回覆  
`mc` 只預期收一組，多出來的就變成畫面上的亂碼

`^[[2;1R` 就是游標位置回報被顯示出來的樣子  
出現兩次，剛好對上兩個分頁  
後面那段 `0/0000\1R1R` 則是背景色查詢的回覆沒被吃乾淨留下來的

解法其實很單純：
- 同一個 Container 的 Console 只開一個分頁
- 如果要同時開好幾個操作畫面，改用 SSH，每個連線會有自己的 PTY

如果 prompt 已經卡住亂碼，可以按 `Ctrl+U` 清掉目前這行，或執行 `reset`

## 參考資料
* <a href="https://pve.proxmox.com/wiki/Linux_Container" target="_blank" rel="noopener">Proxmox Linux Container</a>
* <a href="https://lists.proxmox.com/pipermail/pve-devel/2017-December/029786.html" target="_blank" rel="noopener">add termproxy api call for lxc</a>
* <a href="https://github.com/muesli/termenv" target="_blank" rel="noopener">muesli/termenv</a>
* <a href="https://github.com/minio/mc/issues/3938" target="_blank" rel="noopener">minio/mc#3938 Latest release causes stdout issues</a>
