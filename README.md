# HDM 工具集

一款专为工程测量和道路设计人员打造的桌面工具，支持横断面数据的合并、拆分和计算。

## 功能特性

### 1. HDM 文件合并
- 支持合并南方 CASS 和纬地格式的横断面数据文件
- 支持批量添加多个文件
- 自动识别文件格式
- 灵活设置输出格式和目录

### 2. 断面拆分
- 按桩号将多断面文件拆分为独立文件
- 支持多种格式：纬地、CASS、EICAD、鸿业等
- 预览功能，先看效果再执行
- 支持文件和文件夹批量处理

### 3. 工程测量计算
- 加载测量数据文件（支持 .txt、.dat、.csv 格式）
- 计算纵断面和横断面
- 可视化图表展示
- 灵活设置计算参数

### 4. 自动更新
- 启动时自动检查更新
- 手动检查更新功能
- 静默下载更新

### 5. 用户反馈
- 问题反馈功能
- 功能建议提交
- 开发者联系方式收集

## 支持的横断面数据格式

| 格式 | 扩展名 | 特征 |
|------|--------|------|
| 纬地 (HintCAD) | .hdm | 三行一组结构 |
| 南方 CASS | .HDM | BEGIN 块结构 |
| EICAD | .hdx | ABS 标识 |
| 鸿业 | .txt, .hdm | K+桩号格式 |
| 道路之星 | .TXT | END 结束符 |
| 百图 | .txt, .dat | 灵活输出 |

## 技术栈

- **前端**: Next.js 15 + React 19 + TypeScript
- **UI**: TailwindCSS 4
- **后端**: Tauri 2.0 + Rust
- **包管理**: pnpm

## 开发

### 环境要求

- Node.js 18+
- Rust 1.77+
- pnpm 10+

### 安装依赖

```shell
pnpm install
```

### 开发模式

```shell
pnpm tauri dev
```

### 构建发布

```shell
pnpm tauri build
```

## 项目结构

```
├── src/                    # Next.js 前端源码
│   ├── app/               # App Router 页面
│   │   ├── page.tsx       # 首页（文件合并）
│   │   ├── split/         # 断面拆分页面
│   │   ├── survey/       # 工程测量页面
│   │   └── settings/      # 设置页面
│   ├── components/        # React 组件
│   ├── data/tours/       # 用户引导步骤
│   ├── types/            # TypeScript 类型定义
│   └── styles/           # 全局样式
├── src-tauri/             # Tauri/Rust 后端源码
│   ├── src/
│   │   ├── lib.rs        # 主逻辑
│   │   ├── merger.rs     # 文件合并
│   │   ├── splitter.rs   # 断面拆分
│   │   └── survey.rs     # 测量计算
│   └── Cargo.toml        # Rust 依赖
└── 需求文档/              # 需求分析文档
```

## 用户引导

每个功能模块都配有交互式用户引导，帮助新用户快速上手：
- 点击页面右上角的"操作使用说明"按钮
- 或在设置页面查看功能介绍

## 许可证

MIT License
