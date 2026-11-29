# 顶层 Buff 与顶层倍率

## 分层

顶层用游戏语言描述事实，底层用作用 id 描述计算。两者是同一事实的两种表达。

| 层   | 载体           | 语言                                     |
| ---- | -------------- | ---------------------------------------- |
| 顶层 | 实体 JSON      | 层数、链阶、增伤、暴击率、装备者、出伤者 |
| 底层 | `GeneralTable` | `ActionId`、`add/override`、面板落值     |

顶层 = UI 层要表达的游戏知识。底层 = `coconut-core` 直接吃的纯计算结构。转换见 [compilation.md](compilation.md)。

## 顶层 Buff

一个顶层 Buff 是游戏里真实存在、可开关的效果。它带可设置变量、生效门槛、作用对象与源头。

```ts
interface TopBuff {
  id: string;
  name: string;
  origin: EntityRef; // 来源实体：角色 / 武器 / 声骸 / 套装
  source: SourceRef; // 源头：Markdown 片段定位
  variables: BuffVariable[]; // 可设置变量：层数等
  effects: TopEffect[]; // 效果（游戏语言）
  conditions: TopCondition[]; // 生效门槛，全部 AND
  scope: BuffScope; // 作用对象
  group?: string; // 分组
}
```

字段来源与含义：

| 字段         | 含义                        | 源码对应                                  |
| ------------ | --------------------------- | ----------------------------------------- |
| `origin`     | 来源实体，用于分组与归属    | `BuffInstance.origin`                     |
| `source`     | 回指 Markdown 原文的位置    | 新增；承接实体 `desc` 的溯源需求          |
| `variables`  | 层数等可调量，UI 暴露给用户 | 从「N层」命名抽成显式字段                 |
| `effects`    | 游戏语言的效果声明          | `BuffInstance.zones` 的语义化重写         |
| `conditions` | 生效门槛                    | `BuffInstance.rules` + 乘区级 `condition` |
| `scope`      | 通用 / 全队 / 仅效应 / 指定 | `BuffInstance.scope` 四态                 |
| `group`      | 界面分组                    | `display-meta` 的 `group`                 |

### 可设置变量

层数等变量从命名里抽出来，成为可编辑字段。效果可声明随变量线性变化。

```ts
interface BuffVariable {
  id: string;
  name: string; // 「层数」
  kind: "layers" | "value";
  default: number;
  min: number;
  max: number;
}
```

### 效果

效果用游戏语言写，不直接写 `ActionId`。转模引用同一层表达。

```ts
interface TopEffect {
  zone: string; // 「增伤」「暴击率」「攻击」「效应系数」
  value: number;
  mode?: "add" | "override";
  perVariable?: string; // 随某变量线性变化，如「每层 +5%」
  ref?: TopRef; // 转模：引用某角色面板
  when?: {
    // 效果级门槛：属性 / 伤害类型
    elements?: string[];
    damageTypes?: string[];
  };
}
```

源码里的真实效果形态（`prompts.config.ts` 的武器效果）：

```ts
// 「每层使共鸣技能伤害加成提升5%，可叠14层」
{ buffName: '灼羽1层', scope: 'self',
  zones: [{ zoneId: 'bonusDmg', value: 5 }] }

// 「根据当前攻击的50%额外造成伤害」
{ zoneId: 'extraRatio', value: 0,
  ref: { targetZoneId: 'totalAtk', pct: 50, refOwner: 'self' } }
```

顶层写法把 `perVariable` 与 `refOwner` 显式化，弃用「1层」命名与隐式归属。

### 生效门槛

判别联合，全部 AND。归属用实体引用而非槽位序号，出伤者用 `active`。

```ts
type TopCondition =
  | { kind: "chain"; entity: EntityRef; min: number }
  | { kind: "refinement"; entity: EntityRef; min: number }
  | { kind: "damageName"; pattern: string }
  | {
      kind: "statCompare";
      owner: "self" | "active" | EntityRef;
      stat: string;
      op: "gt" | "ge" | "lt" | "le" | "eq";
      value: number;
    }
  | { kind: "enemyType"; types: EnemyType[] }
  | { kind: "buffActive"; mode: "all" | "any"; ids: string[] };
```

`statCompare` 的 `owner = 'active'` 对应源码 `charIdx = -1`（出伤者）。自封顶（每层 +1、至多 4 层）靠读「不含本 Buff 的面板」实现，编译时保留。

### 作用对象

| 取值          | 含义           |
| ------------- | -------------- |
| `universal`   | 全队 + 效应    |
| `team`        | 全队，不含效应 |
| `effect-only` | 仅效应         |
| `EntityRef[]` | 指定实体       |

## 顶层倍率

一个顶层倍率是一段伤害或治疗的倍率声明。它不是底层 `Damage.value`，而是带基准、公式、归属与源头的事实描述。

```ts
interface TopMultiplier {
  id: string;
  name: string;
  source: SourceRef; // 源头：Markdown 片段定位
  value: number;
  unit: "%" | "flat";
  base: "atk" | "hp" | "def" | "flat"; // 基准维度
  formula: "direct" | "tune" | "effect" | "fixed";
  element?: string;
  damageTypes?: string[];
  hits: number;
  parts?: MultiplierPart[]; // 复合倍率拆解
  owner: OwnerRule; // 归属
  operation?: string; // 对应排轴操作，可缺省
  result: "damage" | "heal" | "effect"; // 顶层语义，含非伤害
}
```

字段来源与含义：

| 字段        | 含义                     | 源码对应                     |
| ----------- | ------------------------ | ---------------------------- |
| `base`      | 倍率的基准维度           | `DamageEntry.damageBaseType` |
| `formula`   | 走哪条乘子链             | `DamageEntry.formula` 四值   |
| `parts`     | `20%攻击*2+15%生命` 拆解 | `DamageRatioPart[]`          |
| `hits`      | 段数                     | `DamageEntry.hits`           |
| `owner`     | 倍率挂给谁               | 新显式字段，见下             |
| `operation` | 对应排轴操作，可无       | 承接「有的倍率没有操作」     |
| `result`    | 伤害 / 治疗 / 效应       | 顶层独有能力，底层只有伤害   |

### 归属规则

装备倍率挂给装备者，怪物倍率挂给场上角色或自己。这类规则显式化，不散落在实体字段里。

```ts
interface OwnerRule {
  attach: "equipper" | "active" | "self" | "target";
}
```

| `attach`   | 含义                 | 场景           |
| ---------- | -------------------- | -------------- |
| `equipper` | 挂给装备该实体的角色 | 武器、声骸     |
| `active`   | 挂给当前出伤者       | 队伍共享效果   |
| `self`     | 挂给自己             | 角色自身技能   |
| `target`   | 挂给目标侧           | 怪物、集谐层数 |

### 复合倍率

```ts
interface MultiplierPart {
  ratioNum: number; // 百分比数值
  mult?: number; // 乘数 *N
  flatValue?: number; // 固定值成分
  base: "atk" | "hp" | "def" | "flat";
}
```

## 源头定位

顶层 Buff 与倍率都带 `SourceRef`，回指实体 `desc` 的 Markdown 片段。选中片段即可绑定，查来源时回到原文。

```ts
interface SourceRef {
  entity: EntityRef; // 哪份实体 JSON
  anchor: string; // Markdown 片段锚点
}
```

锚点格式待定（Q26）：字符偏移 / 段落序号 / 标题锚点。

## 待确认

| 编号 | 问题                                        |
| ---- | ------------------------------------------- |
| Q26  | `SourceRef.anchor` 的格式                   |
| Q28  | 顶层表达是否必须纯 JSON 可序列化            |
| Q33  | `result: 'heal'` 是否扩展 `Generaltable`    |
| 新增 | `variables` 与 `perVariable` 的表达是否够用 |
