# 招聘资料助手 · T01 发布版

Streamlit 应用。求职者视图可搜索招聘资料、查看原文和提问；资料管理视图可单份录入、Excel 批量导入和查看历史资料。

## 启动

```powershell
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

默认地址 http://localhost:8501。

## 配置（AI 功能可选）

本地：把 `.env.example` 复制为 `.env`，填写课堂提供的三项配置。云端：在部署平台的 Secrets 中按同样变量名填写。

```
COURSE_API_KEY
COURSE_BASE_URL
COURSE_MODEL
```

真实密钥只放在 `.env` 或平台 Secrets 中，不提交到 Git。未配置时，搜索、查看原文和 Excel 导入仍可使用，AI 提取/问答会提示缺少配置。

## 首次使用

首次启动是空资料库。切到「资料管理视图 → Excel 批量导入」，导入 `materials/01_教学模拟招聘资料_20条.xlsx`（教师批准的合成教学数据），核对预览后确认导入。

云端 SQLite 在应用重启或重新部署后可能丢失，内测写入不作为永久保存。

## 目录

| 文件 | 说明 |
| --- | --- |
| `app.py` | 应用入口与两种视图 |
| `core/` | 提取、入库、检索、问答等业务模块 |
| `materials/` | 教师核准的合成教学样例 |
| `requirements.txt` | 第三方依赖清单 |
