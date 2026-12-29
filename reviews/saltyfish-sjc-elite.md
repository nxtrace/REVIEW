---
layout: default
title: "🇺🇸 咸鱼云 Saltyfish San Jose Elite 美国圣何塞 9929 CMIN2 VPS 测评"
seo_keywords: "圣何塞VPS, SJC, 咸鱼云, Saltyfish, 9929, CUG VIP, CUG Premium, CMIN2, snapstack, 美国VPS"
redirect_from:
  - /reviews/saltyfish-sjc-elite.md
  - /REVIEW/reviews/saltyfish-sjc-elite.md
---

# 🇺🇸 咸鱼云 Saltyfish San Jose Elite 美国圣何塞 9929 VPS 测评

<div class="back-home" style="margin: 12px 0 24px;">
  <a href="{{ '/' | relative_url }}" style="display: inline-flex; align-items: center; gap: 8px; padding: 8px 12px; background: linear-gradient(135deg, #f8fafc 0%, #eef2f7 100%); border: 1px solid #e5e7eb; border-radius: 999px; color: #1f2937; text-decoration: none; font-size: 14px; font-weight: 600;">
    <span style="font-size: 16px;">←</span>
    <span>返回主页</span>
  </a>
</div>

<div class="toc-container" markdown="1">

## 目录
{: .no_toc }

* TOC
{:toc}

</div>

## 买

### 购买链接

- [**官方购买入口**](https://portal.saltyfish.io/aff.php?aff=610&gid=18)

### 规格对照

<details markdown="1">
<summary>San Jose VPS - Elite Network</summary>

| 套餐 | vCPU | 内存 | SSD | 流量 | 端口 | 月付 |
|---|---:|---:|---:|---:|---:|---:|
| sjc.e1.mini | 1 | 1 GB | 10 GB | 1200 GB | 1 Gbps | ¥45.50 |
| sjc.e1.micro | 1 | 2 GB | 15 GB | 2400 GB | 1 Gbps | ¥94.50 |
| sjc.e1.medium | 2 | 4 GB | 30 GB | 4000 GB | 1 Gbps | ¥203.00 |

> China Mainland Optimized by China Unicom AS10099 (9929) Premium.

</details>

## 评

咸鱼云美国圣何塞 9929 小鸡，三网速度晚高峰都可以跑到800Mbps，  
联通/移动方向延迟低且稳定，适合联通用户选择，电信用户因跨网可能有一定的波动，需谨慎考虑。  

电信 CUG VIP (aka: 9929) 回程 / CTG GIA (aka: CN2 GIA) 去程  
联通 CUG VIP 回程 / CUG VIP 去程  
移动 CMIN2 回程 / CMIN2 去程

## 测

### 路由表现

<details markdown="1">
<summary>线路概览</summary>

**IPv4 路由图**
![ipv4-radar]({{ '/assets/images/saltyfish-sjc-elite/radar.png' | relative_url }})

</details>

<details markdown="1">
<summary>IPv4 去程</summary>

<div align="center">
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4去程/2025-12-25 21.04.58.png' | relative_url }}" alt="IPv4 去程路由 1" width="32%" />
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4去程/2025-12-25 21.05.00.png' | relative_url }}" alt="IPv4 去程路由 2" width="32%" />
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4去程/2025-12-25 21.05.01.png' | relative_url }}" alt="IPv4 去程路由 3" width="32%" />
</div>

</details>

<details markdown="1">
<summary>IPv4 回程 · ICMP</summary>

<div align="center">
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4 回程 · ICMP/2026-04-28 20.13.14.png' | relative_url }}" alt="IPv4 回程 ICMP 1" width="32%" />
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4 回程 · ICMP/2025-12-25 20.56.45.png' | relative_url }}" alt="IPv4 回程 ICMP 2" width="32%" />
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4 回程 · ICMP/2025-12-25 20.56.46.png' | relative_url }}" alt="IPv4 回程 ICMP 3" width="32%" />
</div>

</details>

<details markdown="1">
<summary>IPv4 回程 · TCP</summary>

<div align="center">
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4 回程 · TCP/2026-04-28 20.14.50.png' | relative_url }}" alt="IPv4 回程 TCP 1" width="32%" />
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4 回程 · TCP/2025-12-25 21.01.07.png' | relative_url }}" alt="IPv4 回程 TCP 2" width="32%" />
  <img src="{{ '/assets/images/saltyfish-sjc-elite/IPv4 回程 · TCP/2025-12-25 21.01.08.png' | relative_url }}" alt="IPv4 回程 TCP 3" width="32%" />
</div>

</details>

### 实时监控
- **实时三网 ICMP**：<https://ping.nxtrace.org/d/bdvog263hhr0gc/e4b889-e7bd91-icmpe79b91-e6b58b-v2?orgId=1&var-interval=10s&var-job=All&var-target=Saltyfish.SJC.Elite&from=now-24h&to=now&timezone=browser>
- **实时三网 TCP**：<https://ping.nxtrace.org/d/adpkl567ez280a/e4b889-e7bd91-tcpe79b91-e6b58b-v1?orgId=1&var-interval=10s&var-job=All&var-target=Saltyfish.SJC.Elite:443&from=now-24h&to=now&timezone=browser>
- **官方 Looking Glass**：<https://lg.saltyfish.io/?router=sjc-elite>
- **北京三网延迟监控截图**：
  <details markdown="1">
  <summary>展开查看</summary>
  
  ![北京三网延迟监控截图]({{ '/assets/images/saltyfish-sjc-elite/北京三网延迟监控截图.png' | relative_url }})
  
  </details>

### ITDOG 多地延迟测试

<details markdown="1">
<summary>展开查看</summary>

**白天**
![ITDOG 多地延迟测试 · 白天]({{ '/assets/images/saltyfish-sjc-elite/多地Ping值测试/Saltyfish.SJC.Elite_多地Ping值测试_白天.png' | relative_url }})

**晚高峰**
![ITDOG 多地延迟测试 · 晚高峰]({{ '/assets/images/saltyfish-sjc-elite/多地Ping值测试/Saltyfish.SJC.Elite 多地Ping值测试_晚高峰.png' | relative_url }})

</details>

### 北京四网代理单线程测速

<details markdown="1">
<summary>北京移动晚高峰</summary>

![北京移动晚高峰]({{ '/assets/images/saltyfish-sjc-elite/北京四网代理单线程测速/北京移动晚高峰.jpg' | relative_url }})

</details>

<details markdown="1">
<summary>北京移动白天</summary>

![北京移动白天]({{ '/assets/images/saltyfish-sjc-elite/北京四网代理单线程测速/北京移动白天.jpg' | relative_url }})

</details>

<details markdown="1">
<summary>北京联通晚高峰</summary>

![北京联通晚高峰]({{ '/assets/images/saltyfish-sjc-elite/北京四网代理单线程测速/北京联通晚高峰.jpg' | relative_url }})

</details>

<details markdown="1">
<summary>北京联通白天</summary>

![北京联通白天]({{ '/assets/images/saltyfish-sjc-elite/北京四网代理单线程测速/北京联通白天.jpg' | relative_url }})

</details>

<details markdown="1">
<summary>北京网通晚高峰</summary>

![北京网通晚高峰]({{ '/assets/images/saltyfish-sjc-elite/北京四网代理单线程测速/北京网通晚高峰.jpg' | relative_url }})

</details>

<details markdown="1">
<summary>北京网通白天</summary>

![北京网通白天]({{ '/assets/images/saltyfish-sjc-elite/北京四网代理单线程测速/北京网通白天.jpg' | relative_url }})

</details>

<details markdown="1">
<summary>北京电信晚高峰</summary>

![北京电信晚高峰]({{ '/assets/images/saltyfish-sjc-elite/北京四网代理单线程测速/北京电信晚高峰.jpg' | relative_url }})

</details>

<details markdown="1">
<summary>北京电信白天</summary>

![北京电信白天]({{ '/assets/images/saltyfish-sjc-elite/北京四网代理单线程测速/北京电信白天.jpg' | relative_url }})

</details>

### CDN 测速

<details markdown="1">
<summary>Apple CDN</summary>

![Apple CDN 测速]({{ '/assets/images/saltyfish-sjc-elite/CDN测速/截屏2026-05-08 下午2.53.25.png' | relative_url }})

</details>

<details markdown="1">
<summary>Cloudflare CDN</summary>

![Cloudflare CDN 测速]({{ '/assets/images/saltyfish-sjc-elite/CDN测速/截屏2026-05-08 下午2.53.31.png' | relative_url }})

</details>

### 机器性能跑分

<details markdown="1">
<summary>综合性能跑分（YABS·GB4）</summary>

![综合性能跑分]({{ '/assets/images/saltyfish-sjc-elite/综合性能跑分.png' | relative_url }})

</details>

### IP 解锁

<details markdown="1">
<summary>流媒体 / 平台解锁记录</summary>

![解锁情况]({{ '/assets/images/saltyfish-sjc-elite/解锁情况/2025-12-25 20.48.34.png' | relative_url }})

</details>
