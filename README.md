# zhihu-better-script

一个增强版的知乎简化脚本，基于 "simplify zhihu" 进行优化，提供更专注的阅读体验。

## 功能特性

- 🚫 隐藏顶部导航栏和侧边栏
- 🎯 将专栏正文内容居中显示
- 🔒 屏蔽登录弹窗和干扰元素
- 📱 优化移动端阅读体验
- 🔄 自动刷新机制确保样式立即生效

## 安装使用

1. 安装油猴脚本管理器（Tampermonkey/GreaseMonkey）
2. 点击 [这里](https://github.com/ztxdcyy/zhihu-better-script/raw/main/zhihu_better.js) 安装脚本
3. 刷新知乎页面即可生效

## 支持的页面

- 问题页面 (`https://www.zhihu.com/question/*`)
- 用户主页 (`https://www.zhihu.com/people/*`)
- 话题页面 (`https://www.zhihu.com/topic/*`)
- 搜索页面 (`https://www.zhihu.com/search?*`)
- 关注页面 (`https://www.zhihu.com/follow`)
- 专栏文章 (`https://zhuanlan.zhihu.com/p/*`)
- 专栏主页 (`https://zhuanlan.zhihu.com/*`)

## 技术细节

使用 `GM_addStyle` 注入CSS样式，通过sessionStorage实现智能刷新机制，确保只在首次进入页面时刷新一次。