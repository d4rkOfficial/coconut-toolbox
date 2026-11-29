# 技术约束

| 项       | 约束                                       |
| -------- | ------------------------------------------ |
| 构建     | 不使用 Vite                                |
| 运行时   | Deno                                       |
| UI 库    | Preact                                     |
| 部署     | Cloudflare                                 |
| 样式     | 禁止 TailwindCSS                           |
| 组件库   | 自建                                       |
| 第三方库 | 仅 Preact；Markdown 解析器与组件库自行实现 |
| 数据入口 | 转换层接收既有椰果工具箱数据结构           |

## 目录组织

| 路径                                         | 职责                 |
| -------------------------------------------- | -------------------- |
| `src/coconut-core`                           | 底层纯函数计算引擎   |
| `src/config/coconut-core/wuthering-waves`    | 按游戏注册的计算配置 |
| `src/upstream`                               | 上游数据接入         |
| `src/config/upstream/wuthering-waves/nanoka` | nanoka 上游配置      |

其它模块按同类方式组织：`src/<能力>` + `src/config/<能力>/<游戏>/<来源>`。

上游接入与数据库实现只写接口。仓库形态与分支角色见 [composite.md](composite.md)，总配置对象与 DSL 见 [configuration.md](configuration.md)。

## 注册方式

业务以配置对象注册，不写死在逻辑代码与静态 UI 组织里。新增游戏或上游时新增配置，不改计算与 UI 骨架。

## 计算边界

`coconut-core` 抽象最底层的计算实现。顶层抽象由配置对象承担。
