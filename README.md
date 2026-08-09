# two_sum

两数之和（LeetCode 1）哈希表解法 —— JVAV 包示例。

## 包结构

```
two_sum/
├── jvavpkg.json                 # 包清单（name/type/assets/dependencies）
├── jvavpkg.links                # 超 100MB 资产外链清单（可选）
└── dist/
    └── two_sum-1.0.0-src.jvavpkg  # 源码包（.jvavpkg 格式）
```

## 类型

- `type: plugin` — 源码包，安装后进入 `~/.jvav/packages/two_sum/src/`

## 版本

- Git tag = 版本。当前发布版本 `v1.0.0`。

## 使用

```bash
# 查看包信息
python ..\jvav\src\jvavpkg.py info BR-get/two_sum

# 安装到全局
python ..\jvav\src\jvavpkg.py install BR-get/two_sum

# 安装到项目本地
python ..\jvav\src\jvavpkg.py install BR-get/two_sum --local

# 列出已装包
python ..\jvav\src\jvavpkg.py list

# 卸载
python ..\jvav\src\jvavpkg.py uninstall two_sum
```

> 注意：`examples/two_sum.jvav` 是本包源码的来源，打包时嵌入 `dist/two_sum-1.0.0-src.jvavpkg` 的 `files` 字段。
