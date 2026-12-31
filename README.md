# Scoop Bucket

个人维护的 [Scoop](https://scoop.sh/) bucket，用于安装和管理 Windows 软件。

**本 Bucket 除了通过 Scoop 管理软件版本，还尽可能将软件分散在系统各处的用户数据统一迁移到 Scoop 的 `persist` 目录中，方便集中备份、快速恢复和跨设备迁移。**

部分 Windows 软件默认将配置文件、数据库等用户数据保存在 C 盘，例如 `%LOCALAPPDATA%`、`%APPDATA%` 和 `%USERPROFILE%`，而不是 Scoop 的持久化目录。

针对这类软件，本 Bucket 会根据软件自身的配置存储机制，通过 Manifest 中的 `installer`、`uninstaller` 脚本或其他适当方式，将用户数据重定向到 Scoop 的 `persist` 目录。

## 使用方法

### 添加 本Bucket

```powershell
scoop bucket add scoop-young https://github.com/WangZocean/scoop-young
```
### 更新 Bucket

```powershell
scoop update
```

### 搜索软件

```powershell
scoop search 应用名称
```

### 安装软件

```powershell
scoop install 应用名称
```

### 更新软件

```powershell
scoop update 应用名称
```

## 设计约定：持久化数据统一放在 `persist` 目录

本 Bucket 的目标是：

**尽可能将软件需要长期保留的配置文件、数据库及其他用户数据统一存放在 `scoop\persist\<应用名>\` 下。**

例如：

```text
scoop/
├── apps/
│   └── smooth/
│       ├── current/
│       └── 0.7.1/
│
└── persist/
    └── smooth/
        └── 配置文件及用户数据
```

### 主要优势

- **重装即恢复**：软件升级或卸载后，保留 `persist` 中的数据。重新安装时重新建立持久化链接，尽可能恢复原有配置。
- **集中备份**：所有纳入管理的软件数据统一存放在 `scoop\persist\` 下，方便集中备份和迁移。
- **版本升级无忧**：软件安装目录可以随版本更新而替换，持久化数据独立保存。
- **减少系统残留**：卸载时移除 Bucket 创建的外部目录链接，避免配置数据散落在系统用户目录中。

## 持久化实现方式

根据软件自身的数据存储机制，采用以下方式：

| 软件数据存储方式 | 推荐实现 | 说明 |
|---|---|---|
| 安装目录内的配置目录 | Scoop 原生 `persist` | 无需额外脚本 |
| 安装目录内的配置文件 | Scoop 原生 `persist` | 必要时通过 `pre_install` 创建文件 |
| `%APPDATA%` | Junction | 将外部目录重定向到 `persist` |
| `%LOCALAPPDATA%` | Junction | 将外部目录重定向到 `persist` |
| `%USERPROFILE%` | Junction | 仅在确认目录用途及安全性后使用 |
| 支持自定义配置路径的软件 | 软件原生参数或环境变量 | 优先采用软件官方支持的方式 |
| 支持 Portable 模式的软件 | Portable 模式 + `persist` | 优先使用软件提供的便携模式 |

### 1. Scoop 原生 persist

如果软件直接在安装目录中读写配置文件，可以使用 Scoop 原生的 `persist` 字段。

例如：

```json
{
    "version": "1.0.0",
    "url": "https://example.com/example.zip",
    "hash": "...",
    "persist": [
        "config",
        "data"
    ]
}
```

Scoop 会将指定文件或目录持久化到：

```text
scoop\persist\<应用名>\
```

升级时保留持久化数据，无需额外编写 Junction 脚本。

### 2. 外部目录 Junction

如果软件默认将用户数据保存在 AppData 或其他系统目录中，可以通过 PowerShell 安装脚本将原数据迁移到 `$persist_dir`，再创建 Junction。

例如：

```text
%LOCALAPPDATA%\Example
        ↓ Junction
scoop\persist\example\
```

软件仍然访问原来的路径，但实际数据由 Scoop 统一管理。

编写此类脚本时应注意：

- 使用 `$persist_dir` 获取当前应用的持久化目录。
- 首次安装时优先迁移已有用户数据。
- 不覆盖已有持久化数据。
- 正确处理目录和文件冲突。
- 创建链接前确认目标路径不存在或已被安全处理。
- 卸载时只删除确认属于本 Manifest 的 Junction，不删除实际持久化数据。

### 3. 软件原生配置路径

如果软件支持通过命令行参数、环境变量或配置文件指定用户数据目录，应优先使用软件自身提供的功能。

例如：

```powershell
example.exe --config "$persist_dir\config"
```

具体参数应以软件官方文档为准，不应假设所有软件都支持相同的配置方式。

## 以 Smooth 为例

Smooth 默认将用户数据保存在：

```text
%LOCALAPPDATA%\Smooth
```

因此，本 Bucket 使用 Junction 将其重定向到 Scoop 的持久化目录：

```text
%LOCALAPPDATA%\Smooth
        ↓ Junction
scoop\persist\smooth\
```

Manifest 中的 `installer.script` 主要执行以下操作：

1. 确保 `$persist_dir` 存在。
2. 检查 `%LOCALAPPDATA%\Smooth` 是否已经存在。
3. 如果存在普通目录，将其中原有数据迁移到 `$persist_dir`。
4. 处理已有持久化数据及文件冲突，避免直接覆盖用户数据。
5. 创建指向 `$persist_dir` 的 Junction。

`uninstaller` 则负责移除 `%LOCALAPPDATA%\Smooth` 下由 Manifest 创建的 Junction，保留 `$persist_dir` 中的实际数据。

**升级注意事项：**

对于通过 Junction 重定向用户数据的软件，升级前建议先完全退出软件，避免文件被占用导致迁移或链接操作失败。

同时，建议在软件的设置中关闭内部自动更新，由 Scoop 统一管理软件版本。

## 后续新增软件的约定

新增 Manifest 时，请优先检查软件的配置文件和用户数据实际存储位置。

推荐按照以下优先级选择实现方式：

1. **Portable 模式**：优先使用软件官方提供的便携模式，并通过 `persist` 保存用户数据。
2. **自定义配置路径**：如果软件支持命令行参数或环境变量指定配置路径，优先将其指向 `$persist_dir`。
3. **安装目录内的数据**：使用 Scoop 原生 `persist` 字段。
4. **外部用户目录**：通过 `installer` / `uninstaller` 脚本迁移数据并建立 Junction。

对于使用 Junction 的软件，还应遵循以下要求：

- 安装前检查原目录是否存在。
- 首次安装时保留用户已有数据。
- 不随意覆盖或删除已有持久化数据。
- 避免将普通目录误判为 Junction。
- 卸载时只移除自己创建的链接。
- 不删除 `$persist_dir` 中的实际数据。
- 对于存在文件占用风险的软件，在 `notes` 中提醒用户升级前退出程序。
- 如果软件具有内部更新功能，在确认适用的情况下建议用户关闭。

## 目录结构

```text
scoop-young/
├── bucket/
│   ├── smooth.json
│   └── appname.json
│
├── .github/
│   └── workflows/
│       └── excavator.yml
│
├── LICENSE
└── README.md
```

## 备份与恢复

由于本 Bucket 尽可能将软件用户数据集中保存在 Scoop 的 `persist` 目录中，因此可以通过备份该目录保存已纳入持久化管理的软件数据。

默认位置：

```text
~/scoop/persist/
```

建议备份前关闭相关软件，避免数据库或配置文件正在写入。

恢复时：

1. 安装 Scoop。
2. 添加本 Bucket。
3. 安装需要的软件。
4. 退出相关软件。
5. 将备份的对应应用数据恢复到 `scoop\persist\<应用名>\`。
6. 重新启动软件。

注意：并非所有软件的注册表设置、系统服务、驱动程序及其他系统级数据都包含在 `persist` 中。跨设备恢复时，还需要考虑软件版本和运行环境兼容性。
**不要为了实现配置集中管理而强行持久化所有文件。 例如临时缓存、GPU 着色器缓存、崩溃日志等通常没有必要长期保留。建议只持久化真正有恢复价值的数据。**

## 贡献

本 Bucket 主要为个人使用而维护，不保证对所有软件提供支持。

欢迎通过 GitHub Issue 反馈 Manifest 问题，也欢迎提交 Pull Request。

## 许可

各软件遵循其自身许可证，详见对应 Manifest 的 `license` 字段。

本仓库的 Manifest 文件及自定义脚本以 MIT 许可证发布。
