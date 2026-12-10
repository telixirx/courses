# 课程笔记 · Courses

这里存放专业课与课程学习笔记，基于 **MkDocs Material** 构建，与主站博客 [telixirx's blog](https://telixirx.github.io/) 独立维护。

> 这是 Quiet Light 风格的引用块预览：底色 `#EDE8EF` + 左侧强调紫 `#705697`。

!!! note "目录结构说明"
    按课程在 `docs/` 下新建子文件夹（如 `docs/os/`、`docs/algorithms/`），并在 `mkdocs.yml` 的 `nav:` 中登记即可自动生成侧边栏与顶部标签导航。

!!! tip "Quiet Light 预览提示"
    当前为 **Quiet Light 浅色配色**（深紫色顶栏 `#705697` + 柔和白灰底色 `#F5F5F5` + Quiet Light 语法高亮）。如果当前系统是深色模式，点击右上角图标即可切回浅色模式预览。

## 排版与代码块预览

行内代码效果：`git commit -m "update notes"` 与时间复杂度 $O(n \log n)$。

### Python 示例（带行号与高亮行）

```python linenums="1" hl_lines="6 7"
from dataclasses import dataclass

@dataclass
class CourseNote:
    code: str
    title: str
    credits: int = 3

    def summary(self) -> str:
        # Quiet Light 注释是柔和浅灰，字符串是绿色，关键字是蓝色，函数名是砖红
        return f"[{self.code}] {self.title} ({self.credits}学分)"

note = CourseNote("CS101", "计算机系统基础", 4)
print(note.summary())
```

### C++ 示例

```cpp linenums="1"
#include <iostream>
#include <vector>

int binary_search(const std::vector<int>& nums, int target) {
    int l = 0, r = static_cast<int>(nums.size()) - 1;
    while (l <= r) {
        int mid = l + (r - l) / 2;
        if (nums[mid] == target) return mid;
        if (nums[mid] < target) l = mid + 1;
        else r = mid - 1;
    }
    return -1;
}
```

### LaTeX 数学公式与表格

行内公式：$\sum_{i=1}^{n} i = \frac{n(n+1)}{2}$，以及独立公式：

$$
\text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

| 模块 | 用途 | 对应文件 |
| :--- | :--- | :--- |
| 主题配色 | VS Code Quiet Light 样式 | `docs/stylesheets/quiet-light.css` |
| 站点配置 | 导航与扩展插件 | `mkdocs.yml` |
| 数学公式 | MathJax 3 渲染 | `docs/javascripts/mathjax.js` |
