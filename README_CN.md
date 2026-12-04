# 🌐 新鲜MTProto代理 – 每12小时自动更新

寻找新鲜、可用的Telegram MTProto代理？  
本仓库提供始终更新的免费MTProto代理列表，帮助你绕过审查，以隐私和高速连接Telegram。

> **✅ 建议先试：** [已通过 Telegram 连接测试的代理](https://raw.githubusercontent.com/SoliSpirit/mtproto/master/verified.txt)
>
> [完整列表](https://raw.githubusercontent.com/SoliSpirit/mtproto/master/all_proxies.txt)
> **🕒 更新频率:** 每12小时自动更新

---

## 📄 内容简介

- `verified.txt`：采集服务器最近通过这些代理成功连接到 Telegram 数据中心。
- `all_proxies.txt`：最近七天的频道帖子中去重后的连接链接。已验证的排在前面，其余链接可能尚未测试。

示例行：  
tg://proxy?server=example.com&port=443&secret=ee00000000000000000000000000000000000000

---

## 🔄 自动更新系统

此代理列表由机器人每**12小时**运行脚本生成并推送。  
采集服务每四小时使用 TDLib 抽样测试代理，无需登录账号。连接结果取决于测试时的网络环境。

---

## 💡 如何使用MTProto代理？

1. 复制 `all_proxies.txt` 中的一行  
2. 在手机或桌面浏览器打开  
3. Telegram会自动提示连接代理

你也可以手动将代理链接粘贴到Telegram“数据和存储”设置下的“代理”中。

---

## 🛠️ 如何使用 `check_proxies.sh` 二次检查可用代理

`check_proxies.sh` 脚本会检查 `all_proxies.txt` 中的每个代理，并仅将可访问的代理保存到 `available_proxies.txt`。

### 用法

1. 让脚本可执行：

```bash
chmod +x check_proxies.sh
```

2. 运行它：

```bash
./check_proxies.sh
```

3. 完成后，可用代理将位于 `available_proxies.txt` 中：

```bash
cat available_proxies.txt
```

### 输出示例

```text
Available: 1.2.3.4:443
Unavailable: 5.6.7.8:8443
Done. Working proxies written to available_proxies.txt.
Proxy list:
...
```

---

## ☕ 支持

如果你觉得有用，请给本仓库点个⭐️  

- [English](README.md) 
- [中文](README_CN.md)
- [Русский](README_RU.md)
- [فارسی](README_FA.md)
