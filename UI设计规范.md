# AIFood UI设计规范

## 1. 设计系统概述

### 1.1 设计原则
- **简洁性**: 界面简洁明了，减少用户认知负担
- **一致性**: 保持设计元素的一致性
- **可用性**: 确保所有功能易于访问和使用
- **美观性**: 符合现代审美，提升用户体验

### 1.2 设计语言
- **现代化**: 采用扁平化设计风格
- **智能化**: 通过AI元素体现智能特性
- **健康化**: 以绿色为主色调，体现健康理念

## 2. 色彩系统

### 2.1 主色调
```css
/* 主色 - 健康绿色 */
--primary-color: #4CAF50;
--primary-light: #81C784;
--primary-dark: #388E3C;

/* 辅助色 - 提醒橙色 */
--secondary-color: #FF9800;
--secondary-light: #FFB74D;
--secondary-dark: #F57C00;

/* 警告色 - 危险红色 */
--warning-color: #F44336;
--warning-light: #EF5350;
--warning-dark: #D32F2F;
```

### 2.2 功能色彩
```css
/* 安全等级色彩 */
--safe-green: #4CAF50;    /* 安全可食用 */
--caution-yellow: #FFC107; /* 适量食用 */
--danger-red: #F44336;     /* 谨慎食用 */

/* 中性色彩 */
--background: #F5F5F5;
--surface: #FFFFFF;
--text-primary: #212121;
--text-secondary: #757575;
--border: #E0E0E0;
```

## 3. 字体系统

### 3.1 字体族
```css
--font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
```

### 3.2 字体大小
```css
/* 标题字体 */
--font-size-h1: 24px;
--font-size-h2: 20px;
--font-size-h3: 18px;
--font-size-h4: 16px;

/* 正文字体 */
--font-size-body: 14px;
--font-size-caption: 12px;
--font-size-small: 10px;
```

### 3.3 字重
```css
--font-weight-light: 300;
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-bold: 700;
```

## 4. 间距系统

### 4.1 基础间距
```css
--spacing-xs: 4px;
--spacing-sm: 8px;
--spacing-md: 16px;
--spacing-lg: 24px;
--spacing-xl: 32px;
--spacing-2xl: 48px;
```

### 4.2 布局间距
```css
/* 页面边距 */
--page-padding: 16px;

/* 卡片间距 */
--card-margin: 12px;
--card-padding: 16px;

/* 内容间距 */
--content-gap: 8px;
--section-gap: 24px;
```

## 5. 圆角系统

```css
--radius-xs: 4px;
--radius-sm: 8px;
--radius-md: 12px;
--radius-lg: 16px;
--radius-xl: 24px;
--radius-full: 50%;
```

## 6. 阴影系统

```css
/* 卡片阴影 */
--shadow-card: 0 2px 8px rgba(0, 0, 0, 0.1);
--shadow-card-hover: 0 4px 16px rgba(0, 0, 0, 0.15);

/* 按钮阴影 */
--shadow-button: 0 1px 4px rgba(0, 0, 0, 0.1);
--shadow-button-pressed: 0 1px 2px rgba(0, 0, 0, 0.2);

/* 浮动阴影 */
--shadow-floating: 0 8px 24px rgba(0, 0, 0, 0.12);
```

## 7. 组件设计规范

### 7.1 按钮组件

#### 主要按钮
```css
.primary-button {
    background-color: var(--primary-color);
    color: white;
    border-radius: var(--radius-sm);
    padding: 12px 24px;
    font-size: var(--font-size-body);
    font-weight: var(--font-weight-medium);
    box-shadow: var(--shadow-button);
}
```

#### 次要按钮
```css
.secondary-button {
    background-color: transparent;
    color: var(--primary-color);
    border: 1px solid var(--primary-color);
    border-radius: var(--radius-sm);
    padding: 12px 24px;
    font-size: var(--font-size-body);
    font-weight: var(--font-weight-medium);
}
```

### 7.2 卡片组件

```css
.card {
    background-color: var(--surface);
    border-radius: var(--radius-md);
    padding: var(--card-padding);
    margin: var(--card-margin);
    box-shadow: var(--shadow-card);
}
```

### 7.3 输入框组件

```css
.input-field {
    border: 1px solid var(--border);
    border-radius: var(--radius-sm);
    padding: 12px 16px;
    font-size: var(--font-size-body);
    background-color: var(--surface);
}

.input-field:focus {
    border-color: var(--primary-color);
    outline: none;
    box-shadow: 0 0 0 2px rgba(76, 175, 80, 0.2);
}
```

## 8. 图标系统

### 8.1 功能图标
- 📷 相机/拍照
- 🔍 扫描/搜索
- ⚠️ 警告/提醒
- 📅 日历/时间
- 🍳 烹饪/菜谱
- 👥 用户/健康
- 📊 数据/统计
- ⚙️ 设置

### 8.2 状态图标
- ✅ 成功/完成
- ❌ 错误/失败
- ⏳ 加载/等待
- 🔄 刷新/更新

### 8.3 安全等级图标
- 🟢 绿色圆圈 - 安全
- 🟡 黄色圆圈 - 注意
- 🔴 红色圆圈 - 危险

## 9. 交互规范

### 9.1 点击反馈
- **按钮点击**: 0.1秒缩放动画
- **卡片点击**: 轻微阴影变化
- **列表项点击**: 背景色变化

### 9.2 加载状态
- **页面加载**: 骨架屏
- **数据加载**: 旋转指示器
- **操作加载**: 按钮内加载动画

### 9.3 过渡动画
```css
/* 标准过渡 */
--transition-standard: all 0.2s ease-in-out;

/* 快速过渡 */
--transition-fast: all 0.1s ease-in-out;

/* 慢速过渡 */
--transition-slow: all 0.3s ease-in-out;
```

## 10. 响应式设计

### 10.1 断点系统
```css
/* 手机 */
@media (max-width: 480px) {
    --page-padding: 12px;
    --card-padding: 12px;
}

/* 平板 */
@media (min-width: 481px) and (max-width: 768px) {
    --page-padding: 20px;
    --card-padding: 20px;
}

/* 桌面 */
@media (min-width: 769px) {
    --page-padding: 32px;
    --card-padding: 24px;
}
```

### 10.2 网格系统
```css
.grid {
    display: grid;
    gap: var(--spacing-md);
}

.grid-cols-1 { grid-template-columns: 1fr; }
.grid-cols-2 { grid-template-columns: repeat(2, 1fr); }
.grid-cols-3 { grid-template-columns: repeat(3, 1fr); }
```

## 11. 无障碍设计

### 11.1 颜色对比度
- 确保文字与背景的对比度符合WCAG 2.1 AA标准
- 主要文字对比度 ≥ 4.5:1
- 大号文字对比度 ≥ 3:1

### 11.2 焦点指示
```css
.focus-visible {
    outline: 2px solid var(--primary-color);
    outline-offset: 2px;
}
```

### 11.3 语义化标签
- 使用适当的HTML语义标签
- 提供有意义的alt文本
- 确保键盘导航支持

## 12. 性能优化

### 12.1 图片优化
- 使用WebP格式
- 实现懒加载
- 提供多种尺寸

### 12.2 动画优化
- 使用transform和opacity进行动画
- 避免触发重排和重绘
- 使用will-change属性

---

**设计规范版本**: v1.0  
**更新时间**: 2024年12月  
**适用平台**: 鸿蒙HarmonyOS

