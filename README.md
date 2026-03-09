# 父母健康管理项目

该仓库按“每位被跟踪人一个子项目目录”组织，便于后续扩展到多人。

## 目录结构

- `people/<person_id>/README.md`：该人员项目说明
- `people/<person_id>/docs/`：人工可读的病程与记忆导出
- `people/<person_id>/data/`：结构化事实源（YAML/JSON）

## 当前已建立

- `people/wuqijin/`
  - `README.md`
  - `docs/memory_export_v0.md`
  - `data/source_of_truth_v0.yaml`

## 新增人员建议

为新人员复制相同骨架：

- `people/<new_person_id>/README.md`
- `people/<new_person_id>/docs/memory_export_v0.md`
- `people/<new_person_id>/data/source_of_truth_v0.yaml`

并保持以下原则：

- 只做增量更新
- 区分“已确认事实”和“待补充项”
- 医学结论以正式门诊与影像结果为准
