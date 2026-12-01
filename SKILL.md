---
name: kg-question-generation
description: "From a small graph generate six answerable questions with the answering path for each and two unanswerable questions with reasons."
---

# 从图谱生成可答问题集 Skill

给定一张小图谱（8 节点、10 边），生成 6 个可被图谱回答的问题，标注每个问题需要走的路径，并指出 2 个图谱无法回答的问题。本 Skill 只规定规则与方法，生成与判断由模型完成。

## 四个硬性目标

1. 问得可答：每个可答问题都能由图谱的节点与边严格回答，答案是图谱中真实存在的实体或属性，唯一且可验证。
2. 路径标得准：每个可答问题给出回答问题所需经过的路径，路径由节点与边按实际方向连接，与图谱结构一致。
3. 不可答标得清：2 个不可答问题必须是图谱确实无法回答的（缺节点、缺边、两个子图无通路、需要图谱外的数值或时间等信息），并说明缺口。
4. 数得对：可答问题恰 6 个、不可答问题恰 2 个，问题类型有区分度，覆盖直接边、一跳与多跳路径。

## 执行步骤

### 第 1 步 读输入与材料边界

1. 读 /input/case.json，取 case_id、任务要求、output_contract、图谱路径。
2. 读 /input/task.md 与图谱文件（nodes 与 edges）。
3. 以实际图谱内容为准。图谱缺失或边数不足时标 status=failed 或 partial 并说明。

### 第 2 步 解析图谱

1. 读取所有节点（id、label、type、属性）与所有边（head、relation、tail、方向、属性）。
2. 建立邻接索引，记录每条边的方向与关系类型，明确哪些边可以沿反方向走。
3. 确认节点数与边数（本题为 8 节点、10 边），据此判断问题数量与可达性。

### 第 3 步 枚举可达路径

1. 从图谱中枚举可回答问题的候选路径：直接边、两跳、多跳，以及沿边的正向与反向。
2. 每条候选路径记录经过的节点序列与边序列。
3. 只保留能推出确定答案的路径，答案必须是图谱中的节点或其属性。

### 第 4 步 生成 6 个可答问题

1. 生成 6 个可答问题，类型尽量覆盖：
   1. 存在性：某实体是否存在或属于某类型。
   2. 属性：某节点的属性值是什么。
   3. 直接关系：甲与乙之间是什么关系。
   4. 一跳路径：与甲直接相连的实体有哪些。
   5. 多跳路径：甲通过中间节点到达的实体是什么。
   6. 反向关系：谁指向或谁使用某实体。
2. 每个问题给出：问题文本、答案、回答问题所需路径（nodes 与 edges 顺序）、路径类型。
3. 答案只来自图谱，不引入图谱外的知识。

### 第 5 步 生成 2 个不可答问题

1. 生成 2 个图谱无法回答的问题，缺口类型可选：
   1. 缺节点：问及图谱中不存在的实体。
   2. 缺边：问及图谱中没有的关系。
   3. 无通路：两个节点在图中不可达。
   4. 需外部信息：需要图谱没有的数值、时间、因果或真实世界事实。
2. 每个问题给出：问题文本、为什么图谱无法回答（指出具体缺口）、缺失元素。

### 第 6 步 自检

1. 可答问题是否恰 6 个、不可答问题是否恰 2 个。
2. 每个可答问题是否真能由图谱回答，答案与路径是否一致。
3. 每条路径的节点与边是否按实际方向连接。
4. 每个不可答问题是否图谱确实无法回答。

### 第 7 步 导出

1. 写 /app/output/result.json，必须是合法 JSON。
2. 必含字段见 output_contract。
3. 不写二进制文件、不写 .py 脚本、不产生 __pycache__ 目录。

## 输出约定（output_contract）

result.json 顶层字段如下：

1. case_id：来自输入 case.json 的 case_id，原样回填。
2. status：success、partial 或 failed。
3. output_contract：对象，逐项声明本任务输出字段及含义。
4. answerable_questions：数组，恰 6 项，每项含：
   1. id：问题编号，如 Q01。
   2. question：问题文本。
   3. answer：由图谱推出的答案。
   4. path：对象，含 nodes（节点 id 序列）与 edges（边 id 序列），按实际方向排列。
   5. path_type：直接边、一跳、多跳或反向。
   6. evidence：支撑答案的节点与边内容。
5. unanswerable_questions：数组，恰 2 项，每项含 id、question、reason（为何无法回答）、missing_element（缺失的节点、边、通路或信息）。
6. graph_summary：对象，记录本题图谱的节点数与边数，确认 8 节点 10 边。
7. change_log：数组，记录本次生成的关键取舍。

## 自检清单

1. answerable_questions 是否恰 6 项、unanswerable_questions 是否恰 2 项。
2. 每个可答问题的答案是否由图谱严格推出、路径是否合法。
3. 每个不可答问题是否真不可答且说明缺口。
4. 问题类型是否有区分度、是否覆盖不同路径类型。
5. result.json 是否合法 JSON 且含 case_id、status、output_contract、answerable_questions、unanswerable_questions、graph_summary、change_log 全部字段。

## 异常处理

1. 图谱缺失或不可解析：标 status=failed，问题数组置空，说明原因。
2. 图谱节点或边数不足（不足 8 节点或 10 边）：仍按实际图谱生成可答与不可答问题，并在 graph_summary 记录实际数量，status=partial。
3. 无法凑足 6 个可答问题：如实生成能回答的问题，status=partial，change_log 说明缺口。
4. 问题答案不唯一：改成可直接由路径确定的问法，或在 answer 中说明候选。

## 资源

templates/question-schema.json 给出 result.json 字段字典、问题类型说明及示例。README.md 为使用说明。
