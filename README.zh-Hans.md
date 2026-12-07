# Scriptorium · 笔记 API

[Español](README.md) · [English](README.en.md) · **简体中文**

灵感来自中世纪手稿的数字笔记本。可在羊皮纸风格的界面上写作和编辑，以列表或网格浏览笔记，并按标题或正文搜索。西班牙语前端连接使用 PostgreSQL 的 FastAPI REST API。

## 架构

原生 HTML、CSS 和 JavaScript 前端调用 FastAPI。SQLAlchemy 和 psycopg 将笔记保存到 PostgreSQL。编辑器支持创建、更新和删除笔记，档案页可筛选近期笔记并按标题或日期排序。

## 本地运行

安装 Python 3.12+ 和 PostgreSQL 16+。创建 `notes_db` 数据库及有权访问它的用户，然后执行 `database/schema.sql`。可选加载 `database/seed.sql`。复制环境变量模板并设置 `DATABASE_URL`，再启动 API。

```sh
cp .env.example .env
python3 -m venv .venv
source .venv/bin/activate
pip install -r app/backend/requirements.txt
cd app/backend
uvicorn main:app --reload --port 8000
```

在另一个终端中，从仓库根目录启动前端：

```sh
python3 -m http.server 5173 --bind 127.0.0.1 --directory app/frontend
```

打开[笔记本](http://127.0.0.1:5173/)或 [Swagger UI](http://127.0.0.1:8000/docs)。API 在 `/notes` 上支持 `GET` 和 `POST`，在 `/notes/{id}` 上支持 `GET`、`PUT` 和 `DELETE`。

## 文档与许可证

[API 契约](Notes/api_contract.md) · [数据模型](Notes/ERD.md) · [系统概述](Notes/SYSTEM_OVERVIEW.md) · [GNU GPL v3](LICENSE)
