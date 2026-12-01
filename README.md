# 从图谱生成可答问题集 Skill（kg-question-generation）

给定一张小图谱（8 节点、10 边），生成 6 个可被图谱回答的问题，标注每个问题需要走的路径，并指出 2 个图谱无法回答的问题。

## 目录

```
SKILL.md                          Skill 本体（规则、工作流、自检、异常处理）
templates/question-schema.json    result.json 字段字典、问题类型与示例
README.md                         本文档
```

## 四个硬性目标

1. 问得可答：每个可答问题都能由图谱严格回答，答案唯一可验证。
2. 路径标得准：每个可答问题给出所需路径，与图谱结构一致。
3. 不可答标得清：2 个不可答问题必须真不可答并说明缺口。
4. 数得对：可答恰 6 个、不可答恰 2 个，类型有区分度。

## 使用流程

1. 读 /input/case.json、/input/task.md 与图谱文件。
2. 解析图谱，建立邻接索引。
3. 枚举可达路径（直接边、一跳、多跳、反向）。
4. 生成 6 个可答问题并标注路径。
5. 生成 2 个不可答问题并说明缺口。
6. 自检后写 /app/output/result.json。

## 输出约定

result.json 必含 case_id、status、output_contract、answerable_questions（恰 6 项）、unanswerable_questions（恰 2 项）、graph_summary、change_log。answerable_questions 每条含 id、question、answer、path、path_type、evidence；unanswerable_questions 每条含 id、question、reason、missing_element。

## 限制

- 答案只来自图谱，不引入图谱外知识。
- 路径必须按实际方向连接，不得凭空连线。
- 不可答问题必须指出具体缺口，不能笼统说「答不了」。
- 正式案例由平台提供，本仓库不预置任何正式案例答案。
