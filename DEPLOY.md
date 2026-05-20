# DigiCave 网站部署指南

## 文件清单

解压 `digicave-site.zip` 后得到：
```
digicave-site/
├── index.html    ← 官网（中英双语）
├── CNAME         ← 自定义域名
├── README.md
└── .gitignore
```

## 第一步：推送到 GitHub

在你自己电脑的终端（PowerShell 或 CMD）执行：

```bash
# 1. 克隆空仓库
git clone https://github.com/grape666616-netizen/digicave-cn.git
cd digicave-cn

# 2. 把解压后的 4 个文件复制到这个目录（替换已有的）

# 3. 提交并推送
git add -A
git commit -m "Initial commit: DigiCave website"
git push -u origin master
```

推送时会弹出 GitHub 登录窗口，用你的 GitHub 账号授权即可。

## 第二步：启用 GitHub Pages

1. 打开 https://github.com/grape666616-netizen/digicave-cn/settings/pages
2. Source: **Deploy from a branch**
3. Branch: **master** / **/ (root)**
4. 点 Save
5. Custom domain 填: **digicave.cn**
6. 勾选 **Enforce HTTPS**
7. 等待 1-2 分钟生效

## 第三步：阿里云 DNS 解析

打开 https://dns.console.aliyun.com → 选 digicave.cn → 添加记录：

| 类型 | 主机记录 | 记录值 |
|------|----------|--------|
| CNAME | @ | grape666616-netizen.github.io |
| CNAME | www | grape666616-netizen.github.io |

TTL 默认 600。

## 验证

等待 DNS 生效后（通常 5-30 分钟）：

- https://digicave.cn
- https://www.digicave.cn

两个地址都应该出现带粒子动画的深色官网。
