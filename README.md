# Java 写爬虫总被封 IP？聊聊代理池怎么搭、ScraperAPI 值不值得用这几个问题

写 Java 爬虫的人大概都经历过这一出：本地跑得好好的，丢到服务器上跑了几百个请求，目标网站直接给你 403。再跑，直接变成 429。再跑，IP 被拉黑了，连 ping 都通不了。

这事儿说白了就是网站的反爬机制在认你这个 IP。你用 `HttpClient` 也好，`OkHttp` 也好，`Jsoup` 也好，代码逻辑写得再优雅,只要你一直用同一个出口 IP 高频访问，对面的服务器迟早会把你拉进黑名单。

所以这篇文章想聊清楚几件事：Java 里怎么手写一个代理轮换机制？自己维护代理池到底值不值得？市面上的代理 API 服务跟自己搞有什么区别？以及，如果决定用现成服务，该怎么挑、挑哪个、多少钱。

## 为什么 Java 爬虫尤其容易被限流

Java 写的爬虫一般跑在服务端，往往是定时任务或者后台批量抓取的场景——这跟那种打开浏览器手动点点点的访问模式完全不一样。后台任务的请求节奏太规律了：固定间隔、固定 User-Agent、固定来源 IP，这几个特征叠在一起，简直是给反爬系统递了张身份证。

常见的几种触发方式：

- **请求频率过高**：短时间内同一 IP 发起大量请求
- **User-Agent 单一**：所有请求用同一个客户端标识，容易被指纹识别
- **没有处理 Cookie/Session**：每次请求都像"新访客"，行为异常
- **触发了网站的 JS 挑战或 CAPTCHA**：很多电商、社交平台都上了 Cloudflare、Datadome 这类反爬服务，纯 HTTP 请求根本过不去

所以单纯换 User-Agent 没用，单纯加 `Thread.sleep()` 降速也只能缓解,真正的解法是让你的请求看起来像是从不同的人、不同的地方、用不同的方式发出来的——这就是代理轮换要解决的问题。

## Java 里手动实现代理轮换：能跑,但有代价

如果你想自己搭一套代理轮换机制,Java 标准库其实是支持的。基本思路是维护一个代理列表,每次请求时随机或轮询选一个：

java
import java.net.InetSocketAddress;
import java.net.Proxy;
import java.util.List;
import java.util.ArrayList;
import java.util.concurrent.atomic.AtomicInteger;

public class ProxyRotator {
    private final List<Proxy> proxies = new ArrayList<>();
    private final AtomicInteger index = new AtomicInteger(0);

    public ProxyRotator() {
        proxies.add(new Proxy(Proxy.Type.HTTP, new InetSocketAddress("proxy1.example.com", 8080)));
        proxies.add(new Proxy(Proxy.Type.HTTP, new InetSocketAddress("proxy2.example.com", 8080)));
        // 实际项目里这里应该是从代理服务商拉取的真实列表
    }

    public Proxy nextProxy() {
        int i = index.getAndIncrement() % proxies.size();
        return proxies.get(i);
    }
}


配合 `HttpURLConnection` 或者 `OkHttp` 用起来也不复杂：

java
OkHttpClient client = new OkHttpClient.Builder()
    .proxy(proxyRotator.nextProxy())
    .build();

Request request = new Request.Builder()
    .url("https://example.com/data")
    .build();

Response response = client.newCall(request).execute();


代码层面没什么难度,真正麻烦的是**代理本身从哪来**。免费代理列表上的 IP 普遍存活时间短、速度慢、还经常已经被目标网站标记过——基本只适合写 Demo,放到生产环境跑不了多久就会发现大半代理已经失效了。

如果走付费代理,你还要自己处理：

- IP 失效检测与剔除机制
- 不同地区/国家的 IP 池管理（geotargeting）
- 遇到 CAPTCHA 或 JS 渲染挑战时的降级处理（纯代理是过不了 Cloudflare 这类防护的）
- 并发请求时的连接池和重试逻辑

这些东西不是写不出来,而是**维护成本会持续吃掉你本该花在业务逻辑上的时间**。这也是为什么很多团队到了一定规模,会转向把代理轮换、CAPTCHA 处理、JS 渲染这些"基础设施"外包给专门的爬虫 API 服务,自己的 Java 代码只需要发一个普通的 HTTP 请求。

## 用代理 API 服务,Java 代码能简化成什么样

这类服务的思路是：你不直接连目标网站,而是把目标 URL 作为参数,发给代理服务商的 API 端点,它在背后帮你完成 IP 轮换、CAPTCHA 绕过、必要时的浏览器渲染,然后把抓到的 HTML 原样返回给你。

以 ScraperAPI 为例,Java 里调用起来大概是这样：

java
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.net.URI;

public class ScraperApiExample {
    public static void main(String[] args) throws Exception {
        String apiKey = "你的API_KEY";
        String targetUrl = "https://example.com/product-page";
        String requestUrl = String.format(
            "http://api.scraperapi.com/?api_key=%s&url=%s&render=true",
            apiKey, targetUrl
        );

        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
            .uri(URI.create(requestUrl))
            .build();

        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());
    }
}


你会发现整个代理轮换、IP 池管理、CAPTCHA 处理的逻辑全部消失了——这些都在服务商那一侧完成了。`render=true` 这个参数会触发 JS 渲染（用的是无头 Chromium）,这对那种依赖前端 JS 才能加载出内容的现代网站（比如很多电商详情页）特别关键,纯静态请求根本抓不到数据。

这类服务通常还支持按地区、按国家定向请求（geotargeting）,如果你的业务需要抓取特定地区展示的内容（比如比价、区域定价），这个功能比自己维护多地区代理池省事得多。

## 自建代理池 vs 用 API 服务,到底怎么选

这俩没有绝对的对错,取决于你的项目规模和团队精力。简单列一下：

| 维度 | 自建代理池 | 代理 API 服务 |
|---|---|---|
| 初期成本 | 低（买代理 IP 即可） | 按请求量/套餐付费 |
| 开发工作量 | 高（轮换、重试、CAPTCHA、JS 渲染都要自己写） | 低（一个 HTTP 请求即可） |
| 维护成本 | 持续投入（IP 失效、被封需要不断更新） | 几乎为零（服务商负责） |
| 应对 JS 挑战/CAPTCHA | 需要额外集成无头浏览器 | 通常内置 |
| 适合场景 | 小规模、长期稳定运行、对成本极度敏感 | 中大规模、需要快速上线、抓取目标多样 |

如果你只是偶尔抓几十个页面做个人项目,自己维护几个代理也够用。但一旦涉及到生产环境、定时任务、大批量抓取,而且团队没有专人盯着代理池的健康状态,选一个现成的 API 服务反而是更省钱的选择——你省下来的工程师时间,远比省下来的那点订阅费值钱。

## ScraperAPI 的套餐怎么选

既然提到了 ScraperAPI,这里把它官网目前在售的全部套餐整理出来,方便你按抓取量和预算挑选。所有价格均为月付价,年付有约 10% 的折扣。

| 套餐 | 月价 | API 信用额度 | 并发线程数 | 地理定向 | 适用场景 |
|---|---|---|---|---|---|
| Hobby | $49 | 100,000 | 20 | 仅 US & EU | 个人项目、小规模测试 |
| Startup | $149 | 1,000,000 | 50 | 仅 US & EU | 低量级生产抓取 |
| Business | $299 | 3,000,000 | 100 | 全球（国家级） | 中等规模生产抓取 |
| Scaling（最受欢迎） | $475 | 5,000,000 | 200 | 全球（国家级） | 规模化抓取业务 |
| Professional | $975 | 10,500,000 | 300 | 全球（国家级） | 高频持续抓取 |
| Advanced | $1,975 | 21,500,000 | 500 | 全球（国家级） | 多数据源持续管道 |
| Enterprise | 定制报价 | 22,000,000+ | 500+ | 全球（国家级） | 大型企业定制需求 |

> 所有付费套餐都包含 JS 渲染、高级反爬绕过、自动重试、无限带宽和 99.9% 在线率保障。Scaling 及以上套餐支持 Pay-As-You-Go,信用额度用完后可以按固定单价继续抓取,不会直接断服。

还有一个免费档可以先试试水：每月 1,000 个免费信用额度,最多 5 个并发连接,适合先验证一下你要抓的目标网站能不能用这套方案搞定，再决定要不要升级付费套餐。新注册账号另有 7 天试用期含 5,000 个信用额度,以及 7 天内不满意可退款的政策。

需要提醒一点：信用额度的消耗不是"1 个请求 = 1 个信用额度"这么简单。普通页面是 1 个信用额度,但抓 Amazon 要 5 个,抓 Google/Bing 要 25 个,抓 LinkedIn 要 30 个,如果目标网站有 Cloudflare、Datadome 这类反爬防护,绕过它们还要额外加 10 个信用额度。所以选套餐前最好先估算一下你实际抓取的目标网站类型,别只看额度数字就下单。

如果你想直接查看当前的套餐详情和是否有限时优惠,可以👉[点击这里查看 ScraperAPI 最新套餐与优惠](https://www.scraperapi.com/?fp_ref=coupons)。

## 几个挑选代理服务时容易忽略的细节

除了价格和额度,这几点也值得在选型前确认清楚：

1. **目标网站是否需要 JS 渲染**：如果你抓的是 SPA 类网站（内容靠前端 JS 异步加载）,纯代理服务是没用的,必须确认服务支持无头浏览器渲染。
2. **是否需要特定地区的 IP**：做比价、区域内容抓取的话,US & EU 之外的地区覆盖很重要,这点低价套餐往往不支持,得看清楚每个套餐的地理定向范围。
3. **并发线程数够不够用**：批量抓取的速度直接受并发数限制,如果你的任务量大,光看额度数字不够,还要看并发上限是否匹配你的吞吐需求。
4. **信用额度是否按月清零**：大部分代理 API 服务的额度都是不结转的,规划用量时要按月度峰值来估算,而不是按平均值。

## 写在最后

Java 写爬虫,最容易被忽略的不是解析逻辑,而是"怎么让请求看起来正常"这件事。自己手撸代理轮换当然可以,代码本身不难,真正的成本在后续维护——尤其是遇到 JS 渲染和 CAPTCHA 这种需要额外基础设施的场景,自建方案的复杂度会指数级上升。

如果你不想把工程时间花在维护代理池上,用现成的代理 API 服务把这部分外包出去,是目前大多数中大型抓取项目的实际做法。可以先用👉[免费额度测试一下 ScraperAPI 的实际效果](https://www.scraperapi.com/?fp_ref=coupons)，再根据自己的抓取规模决定要不要升级到对应的付费套餐。
