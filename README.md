# 杨简闻 - 个人网站

> AI应用开发工程师的个人作品集网站
> 
> **🌐 在线访问：** https://yangjianwen1111.github.io/personal-website1/

## 🚀 快速预览

直接在浏览器中打开 `index.html` 即可预览。

## 🌐 部署到 GitHub Pages

### 方法一：使用 GitHub 网页（推荐新手）

1. **创建新仓库**
   - 访问 [GitHub](https://github.com)
   - 点击右上角 `+` → `New repository`
   - 仓库名称填写：`personal-website1`
   - 选择 `Public`
   - 点击 `Create repository`

2. **上传文件**
   - 在仓库页面，点击 `uploading an existing file`
   - 将项目中的 `index.html` 文件拖拽到上传区域
   - 点击 `Commit changes`

3. **启用 GitHub Pages**
   - 进入仓库的 `Settings` 设置页面
   - 左侧菜单找到 `Pages`
   - Source 选择 `Deploy from a branch`
   - Branch 选择 `main`，文件夹选择 `/ (root)`
   - 点击 `Save`

4. **访问你的网站**
   - 等待 1-2 分钟构建
   - 访问：`https://Yangjianwen1111.github.io/personal-website1/`

### 方法二：使用 Git 命令行

```bash
# 1. 进入项目目录
cd yang-jianwen-portfolio

# 2. 初始化 Git 仓库
git init

# 3. 添加所有文件
git add .

# 4. 提交
git commit -m "Initial commit: 个人网站"

# 5. 添加远程仓库（替换为你自己的仓库地址）
git remote add origin https://github.com/Yangjianwen1111/personal-website1.git

# 6. 推送
git push -u origin main
```

然后在 GitHub 仓库的 Settings → Pages 中启用即可。

## ✨ 网站功能

- 🎨 **深色主题** - 现代化深紫色调设计
- 📊 **数据可视化** - 技能雷达图和进度条动画
- 📱 **响应式设计** - 完美适配手机、平板和电脑
- 🌈 **渐变效果** - 流畅的视觉过渡
- 🎭 **滚动动画** - 元素渐入效果
- 🔗 **社交链接** - GitHub 等社交平台链接

## 📝 页面结构

| 模块 | 内容 |
|------|------|
| Hero | 姓名、职业、一句话介绍 |
| 关于我 | 个人简介和数据统计 |
| 技能 | AI技术栈可视化 + 雷达图 |
| 项目 | 5个AI应用项目展示 |
| 经历 | 教育背景 + 工作经历 |
| 联系 | 社交链接 |

## 🔧 自定义修改

### 修改个人信息

编辑 `index.html` 文件中以下内容：

```javascript
// 姓名和职业
<h1>我是 <span class="gradient-text">杨简闻</span></h1>
<p>AI应用开发工程师 · 探索AI边界 · 用技术创造可能</p>

// GitHub 链接（搜索 Yangjianwen1111 替换）
href="https://github.com/Yangjianwen1111"

// 教育和工作经历（搜索"某大学"、"某科技公司"替换）
```

### 添加更多项目

在 `projects` 部分复制以下卡片模板并修改：

```html
<div class="project-card rounded-2xl p-6">
    <!-- 项目图标 -->
    <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-xxx-600 to-xxx-600 flex items-center justify-center mb-4">
        <!-- SVG 图标 -->
    </div>
    <!-- 项目名称 -->
    <h3 class="text-xl font-semibold mb-3">项目名称</h3>
    <!-- 项目描述 -->
    <p class="text-gray-400 text-sm mb-4">项目描述内容...</p>
    <!-- 技术标签 -->
    <div class="flex flex-wrap gap-2 mb-4">
        <span class="px-2 py-1 rounded bg-xxx-600/20 text-xxx-300 text-xs">标签</span>
    </div>
</div>
```

## 📂 项目结构

```
yang-jianwen-portfolio/
├── index.html    # 主页面（包含所有HTML、CSS、JS）
└── README.md     # 说明文档
```

## 🛠️ 技术栈

- **HTML5** - 语义化标签
- **Tailwind CSS** - 原子化CSS框架
- **Chart.js** - 数据可视化图表
- **Vanilla JavaScript** - 交互逻辑

## 📄 许可证

MIT License - 可自由使用和修改

---

Made with ❤️ by 杨简闻
