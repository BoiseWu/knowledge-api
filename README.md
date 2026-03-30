# 知识库管理系统 (Knowledge Base Management System)

基于 Java Spring Boot 开发的企业级知识库管理系统，集成 MySQL 和 Milvus 向量数据库，提供文档管理、智能检索和知识问答能力。

## 功能特性

### 核心功能
- ✅ **文档上传管理** - 支持 PDF、TXT、DOCX 等多种格式
- ✅ **智能文档切片** - 自动将长文档切分为合适的片段
- ✅ **向量化索引** - 使用 Embedding 模型生成向量并存储到 Milvus
- ✅ **语义检索** - 基于向量相似度的智能搜索
- ✅ **知识问答** - 基于检索增强生成 (RAG) 的问答能力
- ✅ **自动更新** - 定时检测文档变化并自动更新索引
- ✅ **版本管理** - 文档版本追踪和历史记录

### 技术栈
- **后端框架**: Spring Boot 2.7.18
- **Java 版本**: JDK 8
- **关系数据库**: MySQL 8.0
- **向量数据库**: Milvus 2.3
- **Embedding**: Ollama (支持本地模型)
- **文档解析**: Apache PDFBox, Apache POI
- **API 风格**: RESTful API

## 系统架构

```
┌─────────────┐
│  HTTP API   │
└──────┬──────┘
       │
┌──────▼──────────────────────┐
│   KnowledgeService          │
│   - 文档管理                 │
│   - 搜索服务                 │
│   - 知识问答                 │
└──────┬──────────────────────┘
       │
       ├─────────────┬─────────────┐
       │             │             │
┌──────▼──────┐ ┌───▼───────┐ ┌──▼─────────┐
│   MySQL     │ │  Milvus   │ │  Embedding │
│  (元数据)    │ │  (向量)    │ │  (Ollama)  │
└─────────────┘ └───────────┘ └────────────┘
```

## 快速开始

### 环境要求

- JDK 8+
- Maven 3.6+
- MySQL 8.0+
- Milvus 2.3+
- Ollama (可选，用于本地 Embedding)

### 1. 安装依赖服务

#### 安装 MySQL
```bash
# macOS
brew install mysql
brew services start mysql

# 创建数据库
mysql -u root -p
CREATE DATABASE knowledge_base CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

#### 安装 Milvus
```bash
# 使用 Docker 安装
docker run -d --name milvus-standalone \
  -p 19530:19530 -p 9091:9091 \
  -v /var/lib/milvus:/var/lib/milvus \
  milvusdb/milvus:v2.3.0-standalone
```

#### 安装 Ollama（用于 Embedding）
```bash
# macOS/Linux
curl -fsSL https://ollama.com/install.sh | sh

# 下载 embedding 模型
ollama pull nomic-embed-text
```

### 2. 配置应用

编辑 `src/main/resources/application.yml`：

```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/knowledge_base
    username: root
    password: your_password

milvus:
  host: localhost
  port: 19530

embedding:
  provider: ollama
  model: nomic-embed-text
  ollama-url: http://localhost:11434
```

### 3. 启动应用

```bash
# 编译项目
mvn clean package

# 运行应用
mvn spring-boot:run

# 或直接运行 jar
java -jar target/knowledge-api-1.0.0.jar
```

应用将在 `http://localhost:8080/api` 启动。

## API 文档

### 文档管理 API

#### 1. 上传文档
```http
POST /api/documents/upload
Content-Type: multipart/form-data

Parameters:
- file: 文档文件 (required)
- category: 分类 (optional)
- tags: 标签 (optional)

Response:
{
  "code": 0,
  "message": "文档上传成功",
  "data": {
    "id": 1,
    "name": "example.pdf",
    "fileType": "pdf",
    "status": 3,
    "chunkCount": 10,
    "indexedChunkCount": 10
  }
}
```

#### 2. 获取文档详情
```http
GET /api/documents/{id}

Response:
{
  "code": 0,
  "message": "Success",
  "data": {
    "id": 1,
    "name": "example.pdf",
    "summary": "文档摘要...",
    "chunkCount": 10
  }
}
```

#### 3. 列出所有文档
```http
GET /api/documents?category={category}&status={status}

Response:
{
  "code": 0,
  "data": [
    {
      "id": 1,
      "name": "example.pdf",
      "category": "技术文档"
    }
  ]
}
```

#### 4. 更新文档
```http
PUT /api/documents/{id}
Content-Type: multipart/form-data

Parameters:
- file: 新的文档文件

Response:
{
  "code": 0,
  "message": "文档更新成功",
  "data": { ... }
}
```

#### 5. 删除文档
```http
DELETE /api/documents/{id}

Response:
{
  "code": 0,
  "message": "文档删除成功"
}
```

### 搜索 API

#### 1. 向量搜索（POST）
```http
POST /api/search
Content-Type: application/json

{
  "query": "如何使用知识库系统",
  "limit": 10,
  "threshold": 0.5,
  "category": "技术文档"
}

Response:
{
  "code": 0,
  "data": {
    "total": 5,
    "items": [
      {
        "chunkId": 123,
        "documentId": 1,
        "documentName": "系统使用手册.pdf",
        "content": "知识库系统使用指南...",
        "score": 0.89,
        "chunkIndex": 2
      }
    ],
    "duration": 125
  }
}
```

#### 2. 简单搜索（GET）
```http
GET /api/search?q=知识库&limit=10&threshold=0.5

Response:
{
  "code": 0,
  "data": { ... }
}
```

### 知识问答 API

#### 1. 知识问答
```http
POST /api/query/qa
Content-Type: application/json

{
  "question": "什么是向量数据库？",
  "topK": 5,
  "threshold": 0.6,
  "includeContext": true
}

Response:
{
  "code": 0,
  "data": {
    "question": "什么是向量数据库？",
    "answer": "向量数据库是...",
    "context": "相关知识上下文...",
    "sources": [...],
    "confidence": 0.85
  }
}
```

## 使用示例

### cURL 示例

#### 上传文档
```bash
curl -X POST http://localhost:8080/api/documents/upload \
  -F "file=@/path/to/document.pdf" \
  -F "category=技术文档" \
  -F "tags=API,教程"
```

#### 搜索知识
```bash
curl -X GET "http://localhost:8080/api/search?q=知识库系统&limit=5"
```

#### 知识问答
```bash
curl -X POST http://localhost:8080/api/query/qa \
  -H "Content-Type: application/json" \
  -d '{
    "question": "如何上传文档？",
    "topK": 3
  }'
```

### Java 示例

```java
// 使用 RestTemplate
RestTemplate restTemplate = new RestTemplate();

// 上传文档
MultiValueMap<String, Object> body = new LinkedMultiValueMap<>();
body.add("file", new FileSystemResource("/path/to/document.pdf"));
body.add("category", "技术文档");

HttpHeaders headers = new HttpHeaders();
headers.setContentType(MediaType.MULTIPART_FORM_DATA);

HttpEntity<MultiValueMap<String, Object>> requestEntity = new HttpEntity<>(body, headers);
ApiResponse response = restTemplate.postForObject(
    "http://localhost:8080/api/documents/upload",
    requestEntity,
    ApiResponse.class
);
```

## 配置说明

### 应用配置 (application.yml)

```yaml
# 文档切片配置
app:
  chunk-size: 1000          # 每个切片的字符数
  chunk-overlap: 100        # 切片重叠字符数
  max-file-size: 104857600  # 最大文件大小 (100MB)
  allowed-file-types: pdf,txt,docx,xlsx

# Embedding 配置
embedding:
  provider: ollama          # 选项: ollama, openai, local
  model: nomic-embed-text   # 模型名称
  ollama-url: http://localhost:11434
```

### 自动更新配置

系统默认开启以下定时任务：

- **文档更新检查**: 每小时检查一次文档是否被修改
- **失败索引重试**: 每30分钟重试失败的索引
- **数据清理**: 每天凌晨2点清理旧数据

可在 `AutoUpdateService.java` 中修改 `@Scheduled` 注解调整时间。

## 数据模型

### 文档表 (kb_document)
- id: 主键
- name: 文档名称
- file_path: 文件路径
- content: 文档内容
- category: 分类
- status: 状态 (0=草稿, 1=已发布, 2=已禁用, 3=处理中)
- version: 版本号
- chunk_count: 切片总数
- indexed_chunk_count: 已索引切片数

### 文档切片表 (kb_document_chunk)
- id: 主键
- document_id: 关联文档ID
- vector_id: Milvus向量ID
- chunk_index: 切片顺序
- content: 切片内容
- index_status: 索引状态 (0=未索引, 1=已索引, 2=失败)

### 更新日志表 (kb_update_log)
- id: 主键
- document_id: 关联文档ID
- operation_type: 操作类型 (UPLOAD, UPDATE, DELETE, INDEX)
- status: 状态
- execution_time: 执行耗时

## 常见问题

### 1. 连接 Milvus 失败
确保 Milvus 服务正在运行：
```bash
docker ps | grep milvus
```

### 2. Embedding 生成失败
检查 Ollama 服务：
```bash
curl http://localhost:11434/api/tags
```

### 3. 文档上传失败
检查文件大小和类型是否符合配置要求。

### 4. 搜索结果为空
- 确认文档已完成索引 (status=1, indexedChunkCount>0)
- 调低 threshold 参数尝试

## 性能优化

### 1. 批量索引
对于大量文档，建议使用批量处理：
```java
// 异步处理多个文档
documents.forEach(doc -> 
    CompletableFuture.runAsync(() -> processDocument(doc.getId()))
);
```

### 2. Milvus 索引优化
根据数据量调整 Milvus 索引参数：
```yaml
# 大数据量使用 IVF_FLAT
# 中等数据量使用 HNSW
# 小数据量使用 FLAT
```

### 3. 缓存策略
对热门查询结果进行缓存。

## 扩展开发

### 支持更多文件格式
在 `DocumentParserService.java` 中添加新的解析方法。

### 集成其他 Embedding 模型
在 `EmbeddingService.java` 中实现新的 provider。

### 添加权限控制
在 Controller 层添加 Spring Security 认证。

## 开发团队

- 开发框架：Spring Boot
- 向量数据库：Milvus
- Embedding：Ollama

## 许可证

MIT License

## 联系方式

如有问题，请提交 Issue。
# knowledge-api
