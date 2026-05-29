# Card Tracker

个人球星卡 / TCG 收藏价值追踪工具。

## 项目目标
追踪手上 10-50 张混合类型卡片（NBA / 足球 / Pokémon 等）在国际市场（eBay / 130point）和国内市场（卡淘 / 集卡）的实时价格，记录历史走势，计算 portfolio 总价值。

## 技术栈
- **语言**: Python 3.11+
- **包管理**: uv (优先) 或 pip
- **数据库**: SQLite (data/cards.db)
- **HTTP**: httpx (异步)
- **动态页面**: Playwright (反爬严格的站点)
- **解析**: BeautifulSoup4 / selectolax
- **任务调度**: GitHub Actions cron (每天一次)
- **Dashboard**: Streamlit (第一版) → 后续考虑 Next.js
- **测试**: pytest

## 数据源
| 平台 | 类型 | 访问方式 | 优先级 |
|------|------|----------|--------|
| 130point.com | eBay 已售数据聚合 | 网页抓取 | P0 |
| eBay Browse API | 在售 listing | 官方 API（需注册） | P1 |
| 卡淘 (kataocard) | 国内二级市场 | 网页 + 可能需 Playwright | P0 |
| 集卡 | 国内 TCG | 网页抓取 | P1 |

## 项目结构
\`\`\`
src/
├── db/          # SQLite schema + ORM
├── scrapers/    # 每个平台一个 module，继承 BaseScraper
├── pipeline.py  # 调度全部抓取
└── dashboard.py # Streamlit UI
data/
├── cards.db          # 不提交 (gitignored)
└── cards_seed.csv    # 初始卡片清单（提交）
\`\`\`

## 关键设计原则
1. **每次抓取都写入 price_history**，永远不覆盖，这样能画走势图
2. **请求间随机 delay 2-5 秒**，单平台单次会话不超过 50 个请求
3. **每张卡可以有多个 search_query**（不同平台命名习惯不同，例如 eBay 用英文、卡淘用中文）
4. **价格单位统一存原币种 + 自动换算到 CNY**（汇率每日抓一次）
5. **失败容忍**：单个 scraper 失败不能影响其他平台抓取

## 合规底线
- 仅本地 / 个人使用，绝不公开部署成对外服务
- 严格遵守每个平台的 robots.txt 和合理请求频率
- eBay 数据优先走官方 Browse API

## 编码风格
- 类型注解必加
- 函数 > 类（除非真的需要状态）
- 每个 scraper 必须有对应的 pytest 单测，用 fixture 喂 HTML 样本，不在测试里发真实请求# Card-Tracer
