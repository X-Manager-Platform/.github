# X-Manager-Platform

> 管理后台系统（pig 与 django-vue3-admin 两个面板）的代码与初始化数据组织。

## 这个组织包含什么

- **私有仓库**（需授权后可见）：管理后台源码、部署包与数据库初始化快照。
- **桌面启动脚本**：`管理后台-一键启动.bat`（由部署包生成），双击后拉起 4 个服务并自动打开 2 个后台登录页。
- 本页仅展示概览；具体仓库、部署步骤与账号信息在获得组织成员权限后，见 `Manager-Deploy` 仓库的 `部署文档.md`。

## 快速开始（已获授权的成员）

1. 让管理员把你的 GitHub 账号加入 **X-Manager-Platform** 组织，并配置 SSH key 或 PAT。
2. 克隆部署总入口到固定路径 `D://github//new`：

   ```bat
   git clone git@github.com:X-Manager-Platform/Manager-Deploy.git D://github//new
   D://github//new//deploy-manager.bat
   ```

3. `deploy-manager.bat` 只处理 **X-Manager-Platform** 本组织的仓库：自动补齐三套源码，并在桌面生成 `管理后台-一键启动.bat`。
4. 按 `D://github//new//部署文档.md` 还原 MySQL / SQLite / Redis 初始化数据并构建产物。
5. 双击桌面 `管理后台-一键启动.bat` 启动系统。

## 说明

- 全部代码与数据仓库均为 **Private**，未授权账号无法访问。
- 本页为公开页面，不包含任何账号口令或内部凭据；敏感信息仅保存在私有仓库的部署文档中。
- 本组织与 `X-Exchange` 完全独立：各自独立的仓库、初始化数据与一键启动脚本，互不交叉。
