# RemoteDesk 更新通道

这个仓库只承载发行包，供 RemoteDesk 客户端检查与下载更新。

## 客户端如何检测

客户端读取 GitHub 最新 Release：

```
GET https://api.github.com/repos/hjj1984/RemoteDesk-updates/releases/latest
```

- 版本号取自 `tag_name`（去掉前缀 `v`），例如 `v1.5.6` → `1.5.6`
- 安装包取第一个 `.zip` 资源（`assets[].browser_download_url`）
- 若资源带 `digest` 字段，会校验 `sha256:...`
- 与本地版本比较，仅当远端更高时才提示用户

## 发布新版本

```bash
gh release create v1.5.6 RemoteDesk-1.5.6.zip \
  --repo hjj1984/RemoteDesk-updates \
  --title "RemoteDesk 1.5.6" \
  --notes "更新说明"
```

客户端每 6 小时检查一次，启动时也会检查。

## 安全说明

- 只从 **https** 下载；带 digest 时强制校验 SHA-256
- 更新在**独立进程**中执行：主程序与服务不会被同一个进程替换
- 安装脚本会先停止服务、结束进程，解压覆盖后重启