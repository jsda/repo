# repo

repo → Settings → Actions → Secrets and variables → Repository secrets → 添加 `TOKEN`。

## 维护

- 每行格式：`上游仓库地址|上游分支|分类|自定义名称`。
- 分类字段优先作为目标分支名称；例如分类为 `free-disk-space`，就同步到 `free-disk-space` 分支。
- 分类留空时，使用第四列自定义名称作为目标分支名称；分类和自定义名称不能同时为空。
- 特殊分类 `backup` 会将源码快照汇总到 `backup` 分支，并以第四列自定义名称作为目录名；未填写名称时使用上游仓库名称。
- 同一个独立目标分支不能配置多个仓库，否则会因覆盖风险而报错。
- 添加仓库：在 `sync-list.txt` 末尾增加一行。
- 修改上游分支、分类或自定义名称：调整对应的第二、第三或第四个字段。
- 暂停某个仓库：在行首添加 `#`。
- 删除仓库：直接删除对应行。
- 手动同步：进入 GitHub 的 Actions → Sync Upstream Repositories → Run workflow。
