# JavHub 安装

1. 在 NAS 或服务器上创建一个目录，例如 `/volume1/docker/javhub`。
2. 在 Docker / Container Manager 中新建 Compose 项目，复制粘贴 [docker-compose.yml](docker-compose.yml)。
3. 把文件顶部的目录改成你刚创建的目录：

   ```yaml
   x-project-dir: &project-dir "/volume1/docker/javhub"
   ```

4. 保存并启动，打开 `http://NAS的IP:3000`。
5. 查看入口日志，复制首次配对码，在网页完成配对：

   ```sh
   docker logs --tail 200 javhub-updater-1
   ```

   该命令可在服务器任意目录执行。容器名称不同的时候，使用配对页生成的日志命令；
   NAS 用户也可以直接打开 `updater` 容器的日志。配对码用于首次验证服务器管理权。完成配对后使用管理员密码登录。

6. 按提示设置 **JavHub 登录密码**，填写基础设置并安装。服务就绪后点击“进入 JavHub”。日常登录与部署管理分别使用各自的密码。

默认网页端口为 **3000**，媒体端口为 **18090**；需要时修改 Compose 中对应的端口。

使用命令行时，将文件保存为项目目录里的 `docker-compose.yml`，在该目录运行：

```sh
docker compose up -d
```

## 升级已有部署

升级前请备份项目目录及数据卷。先更新入口，再从管理页升级应用。已有管理员使用原密码登录 `/_updater/manage`，按提示补设 JavHub 登录密码。请保留 `.javhub/web-auth`，密码恢复见[登录与密码恢复](docs/deployment-manager.md#javhub-登录与密码恢复)。

已有安装保留原目录后启动新版入口，管理页会自动读取已有配置与数据。旧容器已删除时，
也可从 `config/config.yaml` 和 `storage/postgres` 恢复。
空目录仍走首次安装引导。

首次迁移需在网页设置管理员并确认恢复一次。完成后，在原项目目录运行
`docker compose pull`、`docker compose up -d` 即可启动入口；入口会自动补起已启用的
停止或缺失容器。必须保留 `.javhub`、`config`、`data`、`storage` 和原数据卷。
停用可选组件请使用管理页；临时维护需先停止入口，避免它自动补起服务。

如需单独更新入口，请在原项目目录执行 `docker compose pull updater` 和
`docker compose up -d --no-deps updater`。打开部署管理页，已安装的实例点击“检查更新”，
尚未安装的实例继续完成安装。

已有安装的升级方法见 [升级与组件管理说明](docs/deployment-manager.md)。

## 官方翻译包

在 JavHub 的「管理 → 作业 → 翻译 → 创建作业」中点击「获取翻译」或「检查更新」。无需登录 GitHub 或配置令牌。旧版仍提示登录时，请先更新 JavHub 后端。

[下载翻译包 ZIP](https://github.com/Kongmei-ovo/JavHub-Release/archive/refs/heads/translations.zip) · [浏览翻译文件](https://github.com/Kongmei-ovo/JavHub-Release/tree/translations)

独立的 `translations` 分支只存放翻译数据、校验清单和版本号。翻译版本使用 `translations/titles-*` 标签，与安装包版本分开。译名含机器翻译及参考音译，仅供非商业使用。
