# 视觉检索标注平台

永久运行版本：PocketStack 托管 PocketBase 后端 + 豆包网页前端。

- 公开填写页（可 QQ/微信转发）：https://4mm1r19cjqksr.doubao.link/app/app_17jxvnyj29n
- 管理员后台（仅自己保留）：https://4mm1r19cjqksr.doubao.link/app/app_17jxv4dw50w
- PocketBase 原生后台：https://eldvsheulvytnpivajej.pocketstack.host/_/
- 后端 API：https://eldvsheulvytnpivajej.pocketstack.host

当前任务：`vsearch-calibration-60`（60 组，240 张图）。

## 目录

- `index.html`：公开填写页，动态读取进行中的任务和条目，提交写入 PocketBase。
- `admin.html`：管理员后台，密码登录后可看提交、按组汇总、导出 CSV、删除提交。
- `.github/workflows/`：保留的静态页部署配置；当前正式入口使用上面的豆包网页链接。

## 权限

匿名只能读取 `active=true` 的任务/条目并创建 `submissions`；不能读取提交列表；不能创建或修改任务/条目。管理员是 PocketBase superuser。

管理员账号、密码和单包使用说明见交付 zip 内的 `ACCESS.txt` / `README.md`；仓库不存放密码。

## 长期维护

- 新增任务：使用交付包内 `scripts/add_task_pocketstack.py`，上传图片并写入远端。
- 导出：管理员后台直接导出 CSV，或使用 `scripts/export_submissions_pocketstack.py`。
- 本地 240 张图备份在交付包 `assets/`；远端 PocketStack 已存一份。
