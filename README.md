# two_sum

两数之和（LeetCode 1）哈希表解法 —— JVAV 包示例。

建议使用一键安装器获取 `jvav`、`jvavpkg` 和 `enevj`：

```powershell
irm https://jvav-with-u.top/install.ps1 | iex
```

安装后可在项目中使用 `enevj create dev`、`enevj use dev`、`enevj run dev -- jvavpkg list` 管理环境喵。

## 包结构

```
two_sum/
├── jvavpkg.json                 # 包清单（name/type/assets/dependencies）
├── jvavpkg.links                # 超 100MB 资产外链清单（可选）
└── dist/
    └── two_sum-1.1.0-src.jvavpkg  # 源码包（.jvavpkg 格式）
```

## 类型

- `type: plugin` — 源码包，安装后进入 `~/.jvav/packages/two_sum/src/`

## 版本

- Git tag = 版本。当前发布版本 `v1.1.0`。

## 使用

```bash
# 查看包信息
jvavpkg info BR-get/two_sum

# 安装到全局
jvavpkg install BR-get/two_sum

# 安装到项目本地
jvavpkg install BR-get/two_sum --local

# 列出已装包
jvavpkg list

# 卸载
jvavpkg uninstall two_sum
```

> 注意：`two_sum.jvav` 是本包源码，打包时嵌入 `dist/two_sum-1.1.0-src.jvavpkg` 的 `files` 字段。安装由 `jvavpkg` 从 GitHub 仓库文件读取清单与源码包；主程序的发布二进制由 JVAV 的 GitHub Release 托管。
