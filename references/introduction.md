# 引言与相关工作

## 引言要回答的四件事

说明研究为什么必要、已有研究做到什么程度、仍缺什么、本文如何补足。

- 提出的每项贡献都应在后文得到对应证据支持。
- 不允许预告结论，只表达本文的研究计划。
- 引言停在问题与概念层，不提前展开方法实现细节、公式或具体数值。

## 五段骨架

| 段 | 职能 | 长度 |
| --- | --- | --- |
| 1 | 立重要性：任务是什么、为什么值得做 | 1 段 |
| 2 | 路线归并与局限：现有方法分几条路线，每条能做什么、做不到什么、为什么 | 1–3 段 |
| 3 | 缺口：需求拉动或证据冲突 | 1 段 |
| 4 | 本文方法、insight 与贡献列表 | 1–2 段加列表 |
| 5 | 章节导览 | 1 段 |

段落数由创新点数决定。有几个创新点，第 2 段就归并几条路线，一条路线一段：先介绍这条路线做了什么，再指出它的问题。

第 2、3 段是职能划分，不必各占一段。最后一条路线的局限如果正好就是缺口，就接在同一段里写，用 In this context / To address this gap 之类的承接句过渡。

## 第 1 段 立重要性

用可验证的客观事实开篇，重要性由事实自己体现。三选一：

| 情形 | 写法 |
| --- | --- |
| 读者不熟悉的任务 | 一句话定义（什么输入得到什么输出），再给 2–3 个应用场景 |
| 读者已熟悉的任务 | 跳过定义，直接给应用价值与失效后果，可加目标指标 |
| 已知任务的新场景 | 先泛后窄，明确本文场景的输入输出与边界 |

```
[Task] aims to estimate/recover [output] from [input]. [Task] underpins applications such as [x], [y], and [z].
```

不使用「随着…的快速发展」「受到了广泛关注」「具有重要的理论意义和应用价值」开头。

## 第 2 段 路线归并与局限

这一段决定引言的成败。

### 先归并，再逐条

按问题或研究路线组织，不逐篇罗列，不按年份排队。先给出分类，再逐条写「能做什么 + 但做不到什么 + 为什么做不到」。

```
Existing approaches can be roughly categorized as [A] [1–5], [B] [6–9], and [C] [10–13].
```

### 综述按路线加代价

先说这条路线解决什么，再说它付出什么代价、存在什么问题或局限。

```
Traditional methods ... However, they ... because ...
Recently, ...-based methods ... However, they still ... because ...
```

多条路线并列时，每条一句话给能力、一句话给代价：

```
Each of these methods has drawbacks, for example, [A] is sensitive to [X] [13], [B] requires [Y] [14],
and [C] is computationally intensive in [Z] scenarios [15].
```

### 局限必须给机理原因

局限等于可观测的现象加上技术原因，两者缺一不可。只有现象没有原因，说明还没有读懂文献。

```
These methods are effective to distinguish noise and non-coherent interference but cannot
deal with early reflections that generate coherent interference.
```

### 链条终点对齐本文

这条链上最后一个局限，必须正是本文要解决的那一个，并与第 4 段的方法衔接。

### 批评指向具体对象

指出具体方法的具体动作，不写「现有方法考虑不周」「研究尚不充分」。

### 数字锚定

需要列举进展时，每条挂实测数字与代价，并给出成立条件：

```
In [19], ... achieved an accuracy of 0.04%. In [21], ... the precision was improved to 0.031 μm,
but the algorithm is computationally expensive and only applicable to cases below 10 μm.
```

### 禁止先摆朴素方案

不先描述一个朴素方案，再说「本文在它基础上改进」，这种叙述容易把整篇工作读成局部修补。直接以挑战本身起手。

## 第 3 段 缺口

合法来源只有两种。

**需求拉动**：应用端要求提高，现有方法够不着。

```
Currently, industrial fields such as aerospace impose higher requirements on the performance
of [X], urgently calling for [Y] with high accuracy and stability.
```

**证据冲突**：不同证据体系讲出的结论对不上，还没拼成一张一致的图。这比「没人研究过」有价值。

不使用「相关研究较少」「尚无文献报道」「仍存在许多争议，尚需进一步探讨」。

### 研究问题显式化

缺口可落成编号研究问题，写明后文要回答什么：

```
The following research questions are addressed.
1. Are [X] valid features for [Y]?
2. What changes can be detected?
3. What is the minimum number of [Z] required, and which parameters are most appropriate?
```

也可用 First / Second / Third 拆成平行条目。

### 不写防御性内容

引言不写「本文不做什么」和「为什么不做什么」，也不预先回应审稿人可能提出的质疑。研究范围在第 1 段正面陈述，适用边界与失效条件留到讨论或结论陈述一次。

## 第 4 段 方法、insight 与贡献

### 抓手句

```
In this paper, we propose [Method], a novel [type] for [task].
Our key idea is to [insight].
Specifically, [Method] [step 1]; [step 2]; and [step 3].
In contrast to prior methods that [behaviour], [Method] [different behaviour], which [benefit].
```

思路来自相邻领域已验证的方法时显式引出，同时交代来源可靠性与本文的具体做法：

```
Motivated by the importance of [X], and different from previous methods that use [X] as input
features, we propose to ...
```

### insight 说人话

不把简单流水线包装成抽象概念加一堆新术语。insight 是可验证的机理陈述：

```
We show that for [condition A] the [quantity] approximates zero, while for [condition B]
this value becomes significantly larger.
```

### 贡献列表

```
The main contributions of this paper are summarized as follows:
1) We propose [scheme/algorithm] for [problem], which [key idea].
2) We [formulate / derive a closed-form expression for / prove] [X], which [what it enables].
3) We validate [Method] on [datasets / scenarios] against [baselines].
```

四条规则：

- 2–4 条，每条是独立贡献，不是同一想法换说法。
- 动词开头：We propose / formulate / derive / prove / validate。
- 每条在后文可验证，对应一个定理、一个算法或一张图表，没有对应内容的不列为贡献。
- 末条通常是实验验证安排。

不把常规推导步骤包装成独立贡献。每条贡献必须与第 2、3 段指出的问题一一对应。贡献列表只写本文做了什么，不写结果数值，也不预告性能结论。

## 第 5 段 章节导览

```
The remainder of this paper is organized as follows. Section II describes the system model.
Section III presents the proposed algorithm. Section IV reports the numerical results.
Section V concludes the paper.
```

## 写作顺序

引言最后写，且倒着写。

1. 先用一句话写出本文贡献。
2. 由贡献倒推第 3 段的缺口。
3. 由缺口倒推第 2 段要归并哪几条路线。
4. 最后写第 1 段，选择漏斗宽度使其正好导向缺口。

## 段落衔接

段间使用显式转折与承接（但是、然而、据此）。上段末句的话题作为下段首句的主语，避免主语频繁跳转。每段首句即该段论点，一段只承载一个论点。

## 句际与用词衔接

段落内部的逻辑靠句子之间、词语之间的衔接维持，写到句子和词语一级才成立。

- 前一句给出的对象，后一句接着陈述，不凭空引入新主语。
- 因果、转折、递进、例证关系用对应的连接词写明，不靠读者自行脑补。
- 指代明确：this、these、it 所指的对象在前文唯一可查。
- 术语前后一致：同一事物全篇用同一个词，不换说法，也不用未经定义的缩写。
- 全文读一遍，从第一句到最后一句能顺着读下来，中间没有跳跃或断裂。

## 相关工作

按问题或研究路线组织，不逐篇罗列。综述按「路线加代价」归并：先说这条路线解决什么，再说它付出什么代价、存在什么问题或者局限。逐句核对每处引用的功能（背景、方法、对比、局限），不凭印象概括他人工作。

若目标期刊另设相关工作章节，详细对比放该章，引言只保留论证链。

## 核查项

1. 引言末尾的每条贡献，是否都能在方法或结果章找到对应证据。
2. 第 2、3 段列出的每个问题，在贡献列表里是否有对应条目。
3. 每条局限是否给出了技术原因，而非只陈述现象。
4. 缺口是否来自需求提高或证据冲突，而非「没人做过」。
5. 是否出现结论式预告或具体数值、公式。
6. 相关工作是否仍按文献逐篇罗列而非按路线归并。
7. 每处引用的功能是否与实际文献内容相符。
8. 相邻段落之间是否有显式衔接手段。
9. 术语是否与方法、实验、图表完全一致。
10. 是否使用了 first / optimal / in all cases 之类未经证明的绝对表述。
11. 是否出现「本文不做什么」「为什么不比较」这类预先自我辩解的表述。
12. 每句话是否承接前句、指向后句，指代是否唯一可查，术语是否前后一致，全文能否顺着读通。
