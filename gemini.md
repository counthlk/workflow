# Gemini 工作流：元工作流

这是驱动工作流开发工作流的核心指令集。

## 第一阶段：需求分析与任务规划

1.  **读取需求**:
    - 读取 `requirment.md` 文件内容。
    - 如果文件为空，则停止执行并提示用户输入需求。

2.  **创建看板**:
    - 读取 `prompts/task_decomposition_prompt.md` 中的提示。
    - 结合 `requirment.md` 的内容，生成任务列表。
    - 将任务列表保存为 `kanban/todo.json` 文件。每个任务应包含 `id`, `title`, `description`。

## 第二阶段：任务执行循环

1.  **检查待办列表**:
    - 读取 `kanban/todo.json`。
    - 如果列表为空，则进入第三阶段。

2.  **处理任务**:
    - 从 `todo.json` 中取出第一个任务，并将其移动到 `kanban/doing.json`。
    - **(此步骤将在后续迭代中完善)** 根据任务内容，执行相应的操作（例如，创建文件、修改代码、等待用户输入等）。
    - **(当前版本)** 简单地将任务从 `doing.json` 移动到 `kanban/done.json` 以模拟完成。

3.  **循环**:
    - 重复第二阶段，直到 `kanban/todo.json` 为空。

## 第三阶段：迭��收尾

1.  **生成变更日志**:
    - 读取 `kanban/done.json` 中的所有任务。
    - 生成 `changelog.md` 的新增条目草稿。
    - 提示用户确认或修改该草稿。

2.  **提交Git**:
    - **注意：所有Git提交信息都必须使用英文。**
    - 等待用户确认变更日志。
    - 执行 `git add .`
    - 执行 `git commit -m "feat: Complete a new iteration"` (提交信息可由用户自定义)。
    - 提示用户整个工作流执行完毕。
