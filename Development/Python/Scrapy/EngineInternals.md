# Scrapy 引擎内部机制

Scrapy 是基于事件循环和 Twisted 的异步爬虫框架。一个请求从 Spider 产生，经 Scheduler 排队、Downloader 下载，再由 Spider 解析；数据项最终由 Item Pipeline 处理。

## 核心组件

```text
Engine
├── Scheduler
├── Downloader
├── Spider
├── Item Pipeline
└── Settings / Signals
```

| 组件 | 职责 |
| --- | --- |
| Engine | 协调请求、响应和回调 |
| Scheduler | 保存并调度待抓取 Request |
| Downloader | 执行 HTTP 请求并生成 Response |
| Spider | 产生 Request、解析 Response、产出 Item |
| Item | 表达抓取字段的数据结构 |
| Pipeline | 清洗、验证、去重和持久化 |
| Settings | 控制并发、延迟、中间件与扩展 |

## 请求生命周期

```mermaid
sequenceDiagram
    participant Spider
    participant Engine
    participant Scheduler
    participant Downloader
    participant Pipeline

    Spider->>Engine: yield Request
    Engine->>Scheduler: enqueue
    Scheduler-->>Engine: dequeue
    Engine->>Downloader: download
    Downloader-->>Engine: Response
    Engine->>Spider: callback(response)
    Spider-->>Engine: Item / Request
    Engine->>Pipeline: process_item
```

Scrapy 不会因为一个请求阻塞整个事件循环。并发数、下载延迟、自动限速、超时和重试共同决定吞吐与目标站点压力。

## Spider

```python
import scrapy


class QuoteSpider(scrapy.Spider):
    name = "quotes"
    start_urls = ["https://quotes.toscrape.com/"]

    def parse(self, response):
        for quote in response.css("div.quote"):
            yield {
                "text": quote.css("span.text::text").get(),
                "author": quote.css("small.author::text").get(),
            }

        next_page = response.css("li.next a::attr(href)").get()
        if next_page:
            yield response.follow(next_page, callback=self.parse)
```

`parse` 既是数据解析入口，也可以生成后续请求，从而形成异步抓取图。

## Scheduler

Scheduler 保存待处理请求并决定调度顺序。默认使用去重过滤器避免重复 Request，实际顺序还受优先级、深度、并发和重试策略影响。

需要注意：

- URL 规范化不完整会产生重复抓取；
- 超大站点需要分布式队列和持久化调度；
- 全站去重集合会占用内存，应根据规模设计后端。

## Downloader 与中间件

Downloader 负责发送 HTTP 请求。Downloader Middleware 可处理代理、Cookie、重试和请求签名，Spider Middleware 则在响应进入或离开 Spider 时介入。

```python
DOWNLOAD_DELAY = 0.5
CONCURRENT_REQUESTS = 16
RETRY_TIMES = 2
ROBOTSTXT_OBEY = True
```

示例参数必须在遵守站点条款、robots.txt、访问频率和法律法规的前提下使用。

## Item 与 Pipeline

```python
import scrapy


class QuoteItem(scrapy.Item):
    text = scrapy.Field()
    author = scrapy.Field()
```

```python
class NormalizePipeline:
    def process_item(self, item, spider):
        item["author"] = item.get("author", "").strip()
        return item
```

Pipeline 可通过 `process_item`、`open_spider`、`close_spider` 管理资源。涉及数据库或网络 I/O 时，应使用异步客户端或把阻塞任务放入受控线程池。

## 项目流程

```bash
scrapy startproject myproject
cd myproject
scrapy genspider example example.com
scrapy crawl example -O quotes.json
```

## 排障重点

| 现象 | 优先检查 |
| --- | --- |
| 只抓第一页 | 回调、`response.follow` 与 URL 过滤 |
| 403/429 | Header、Cookie、限速、代理与站点策略 |
| 重复数据 | Request 去重、业务主键和 Pipeline 去重 |
| 内存持续上升 | 去重集合、缓存、未关闭资源与大 Item |
| 吞吐过低 | 并发、延迟、DNS、下载器瓶颈和目标端限流 |

爬虫应尊重目标站点的服务条款和 robots 规则，避免绕过访问控制或对目标造成过高负载。
