# OpenCut Web 操作使用书

## 1. 文档目的

本文用于指导你在本地使用 OpenCut Web 版完成基础视频编辑流程，包括：

- 启动项目
- 创建与管理项目
- 导入素材并在时间线上编辑
- 预览与导出
- 常见报错处理

---

## 2. 环境准备

### 2.1 必需

- Windows PowerShell
- Bun（已安装即可）

### 2.2 可选

- Docker Desktop（用于本地 DB/Redis）
- 如果没有管理员权限可跳过 Docker，核心编辑功能仍可使用

---

## 3. 首次启动

在仓库根目录执行：

```powershell
Copy-Item apps/web/.env.example apps/web/.env.local
bun install
bun dev:web
```

启动后访问：

- `http://localhost:3000`

---

## 4. 如果 bun 命令不可用

若终端提示 `bun` 未识别，在当前 PowerShell 先执行：

```powershell
$BUN_EXE = "C:\Users\YapingQu\AppData\Local\Microsoft\WinGet\Packages\Oven-sh.Bun_Microsoft.Winget.Source_8wekyb3d8bbwe\bun-windows-x64\bun.exe"
$env:Path = "$env:Path;$(Split-Path $BUN_EXE)"
Set-Alias bun $BUN_EXE
bun -v
```

看到版本号后，再执行：

```powershell
bun install
bun dev:web
```

---

## 5. 进入系统后的页面说明

### 5.1 项目页（`/projects`）

可执行操作：

- 新建项目（New project）
- 搜索项目
- 网格/列表切换
- 按创建时间、更新时间、名称、时长排序
- 批量选择后复制/删除
- 单项目右键：重命名、复制、信息、删除

### 5.2 编辑器页（`/editor/{project_id}`）

界面主要由四部分组成：

- 左侧：素材面板（Assets）
- 中间：预览面板（Preview）
- 右侧：属性面板（Properties）
- 底部：时间线（Timeline）

---

## 6. 基础操作流程（推荐）

### 步骤 1：新建项目

在项目页点击 `New project`，系统会进入编辑器。

### 步骤 2：导入素材

在素材区导入视频/图片/音频素材。

### 步骤 3：放入时间线

将素材拖入时间线轨道，形成片段元素（element）。

### 步骤 4：编辑时间线

常见编辑动作：

- 移动片段位置
- 分割片段（在播放头位置）
- 删除片段
- 复制片段
- 调整入点/出点（trim）
- 调整轨道静音/可见性

### 步骤 5：调整属性

在右侧属性面板可修改：

- 位置、缩放、透明度等基础参数
- 特效参数
- 蒙版参数
- 部分属性可打关键帧

### 步骤 6：预览检查

使用播放控制预览时间线内容，确认节奏和画面。

### 步骤 7：导出

点击编辑器顶部 `Export`：

- 选择格式（如 mp4/webm）
- 选择质量
- 选择帧率
- 可选是否包含音频

导出完成后保存输出文件。

---

## 7. 项目管理说明

- 项目数据保存在本地浏览器存储（IndexedDB/OPFS）
- 会自动保存（编辑后无需手动保存）
- 退出项目前会尝试更新项目缩略图
- 删除项目会同时清理该项目关联素材

---

## 8. 常见问题排查

### 8.1 报错：`bun` 不是内部或外部命令

原因：终端 PATH 未加载 Bun。  
处理：按第 4 节临时注入路径后重试。

### 8.2 报错：`Unable to acquire lock ... .next/dev/lock`

原因：已有一个 `next dev` 正在运行。  
处理：

```powershell
$pid = (netstat -ano | findstr :3000 | findstr LISTENING | ForEach-Object { ($_ -split '\s+')[-1] } | Select-Object -First 1)
if ($pid) { taskkill /PID $pid /F }
if (Test-Path "apps/web/.next/dev/lock") { Remove-Item "apps/web/.next/dev/lock" -Force }
bun dev:web
```

### 8.3 打开页面报环境变量校验错误（Zod）

原因：`apps/web/.env.local` 不存在或缺字段。  
处理：复制 `apps/web/.env.example` 到 `apps/web/.env.local` 后重启 `bun dev:web`。

### 8.4 没有管理员权限，Docker 安装失败

影响：与 DB/Redis 强相关的接口功能可能不可用。  
结论：可先继续使用 Web 编辑器核心能力（项目、本地编辑、预览、导出）。

---

## 9. 每日使用最短命令

```powershell
bun install
bun dev:web
```

访问：`http://localhost:3000`

