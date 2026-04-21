# Obsidian 公式显示配置指南

## 问题：公式显示为代码而不是渲染后的数学公式

## 解决方案

### 方法1：在 Obsidian 设置中启用（推荐）

1. **打开 Obsidian 设置**
   - 按 `Ctrl + ,`（Windows）或 `Cmd + ,`（Mac）
   - 或点击左下角的齿轮图标

2. **找到"编辑器"设置**
   - 在左侧菜单中找到"编辑器"
   - 找到"自动检测数学公式"选项
   - **确保此选项已启用** ✓

3. **找到"文件与链接"设置**
   - 找到"检测 YAML"
   - 启用"自动检测数学公式"相关选项

4. **重启 Obsidian**
   - 关闭并重新打开 Obsidian

---

### 方法2：手动启用公式语法

在 Obsidian 中，公式需要用特定的标记包围：

#### 行内公式（单美元符号）

```markdown
这是行内公式：$E = mc^2$
```

显示为：这是行内公式：\(E = mc^2\)

#### 块级公式（双美元符号）

```markdown
$$
\int_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$
```

显示为：
\[
\int_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
\]

---

### 方法3：检查公式语法

确保你的公式使用正确的 LaTeX 语法：

#### 正确示例

```markdown
# 行内公式
横向加速度：$a_y = v_x(\dot{\beta} + \dot{\varphi})$

# 块级公式
$$
m v_x(\dot{\beta} + \dot{\varphi}) = F_{y,f} + F_{y,r}
$$

# 矩阵
$$
\begin{bmatrix}
\dot{\beta} \\
\ddot{\varphi}
\end{bmatrix}
=
\begin{bmatrix}
-\frac{2(C_f+C_r)}{mv_x} & -\frac{2(C_f l_f + C_r l_r)}{mv_x^2} \\
-\frac{2(C_f l_f - C_r l_r)}{I_{zz}} & -\frac{2(C_f l_f^2 + C_r l_r^2)}{I_{zz} v_x}
\end{bmatrix}
$$
```

#### 常见错误

❌ 错误：没有美元符号
```markdown
\dot{\beta}  # 这样只显示代码
```

✅ 正确：用美元符号包围
```markdown
$\dot{\beta}$  # 这样会渲染成公式
```

---

### 方法4：安装增强插件（可选）

如果内置支持不够，可以安装插件：

1. **打开设置**
   - `Ctrl + ,`

2. **找到"社区插件"**
   - 点击"浏览"
   - 搜索并安装：
     - **Math Plus** 或
     - **Advanced Mathematics**

3. **启用插件**
   - 安装后，在插件列表中启用

---

## 快速测试

创建一个测试笔记，复制以下内容：

```markdown
# 公式测试

## 行内公式测试
爱因斯坦质能方程：$E = mc^2$

## 块级公式测试
$$
\int_{0}^{\infty} e^{-x^2} dx = \frac{\sqrt{\pi}}{2}
$$

## 复杂公式测试
$$
m v_x(\dot{\beta} + \dot{\varphi}) = F_{y,f} + F_{y,r}
$$

## 矩阵测试
$$
\begin{bmatrix}
a & b \\
c & d
\end{bmatrix}
$$
```

如果这些公式正常显示，说明配置成功！

---

## 常用 LaTeX 语法参考

### 上标和下标
- 上标：`x^2` → \(x^2\)
- 下标：`v_x` → \(v_x\)
- 组合：`x^{2n}` → \(x^{2n}\)

### 分数
- 简单：`\frac{a}{b}` → \(\frac{a}{b}\)
- 复杂：`\frac{numerator}{denominator}`

### 希腊字母
- `\alpha` → \(\alpha\)
- `\beta` → \(\beta\)
- `\varphi` → \(\varphi\)
- `\delta` → \(\delta\)

### 导数和微分
- 导数：`\dot{x}` → \(\dot{x}\)
- 二阶导数：`\ddot{x}` → \(\ddot{x}\)
- 偏导数：`\frac{\partial f}{\partial x}` → \(\frac{\partial f}{\partial x}\)

### 矩阵
```latex
$$
\begin{bmatrix}
a & b \\
c & d
\end{bmatrix}
$$
```

### 求和与积分
- 求和：`\sum_{i=1}^{n} x_i` → \(\sum_{i=1}^{n} x_i\)
- 积分：`\int_{0}^{\infty} f(x) dx` → \(\int_{0}^{\infty} f(x) dx\)

---

## 故障排除

### 问题1：公式仍然不显示

**检查清单**：
- [ ] 确认"自动检测数学公式"已启用
- [ ] 确认公式用 `$` 或 `$$` 包围
- [ ] 确认 LaTeX 语法正确
- [ ] 重启 Obsidian

### 问题2：部分公式显示，部分不显示

**可能原因**：
- 特殊字符需要转义（如 `_`, `*`）
- 在代码块中不会渲染公式

**解决**：
- 确保 `$` 和 `$$` 前后有空行
- 检查是否有冲突的 Markdown 语法

### 问题3：公式渲染很慢

**解决**：
- 减少单个文档中的公式数量
- 使用更简单的公式表达式

---

## 配置文件位置

Obsidian 配置文件位置：
```
D:\新建文件夹\整理后\AI开发项目\claude_code\ai-avatar-system\research_obsidian\.obsidian\
```

主要配置文件：
- `app.json`：应用设置
- `appearance.json`：外观设置
- `community-plugins.json`：插件列表

---

**如果问题仍未解决，请检查**：
1. Obsidian 版本是否过旧（建议更新到最新版）
2. 是否有其他插件冲突
3. 重启 Obsidian 后再测试
