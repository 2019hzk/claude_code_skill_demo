# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

知识库文件导入服务的前端界面，单文件 HTML 应用，无构建依赖。

## 后端依赖

前端预期连接后端 API 服务 (`http://127.0.0.1:8000`)：

| 接口 | 方法 | 说明 |
|------|------|------|
| `/upload` | POST | 上传文件，返回 `{task_id}` |
| `/status/{taskId}` | GET | 轮询任务状态，返回 `{status, done_list, running_list, durations}` |

## 核心逻辑

- PDF 文件经过 8 个处理节点
- MD 文件经过 7 个处理节点（跳过 pdf_to_md）
- 进度条和日志时间线根据后端返回的状态实时更新



我也不知道修改了什么，反正是修改了