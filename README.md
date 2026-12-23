# **Clawdbot安装教程：从零开始到接入飞书！**

> 📖 **纸质书《OpenClaw超级个体实操手册》已上市！** 清华大学出版社出版，在开源教程基础上全面重写+逐条验证。🛒 [京东专属购买链接（¥42，原价¥59.8）](https://item.jd.com/14669463.html)

> 🔑 **需要 API 调用？** 用 [TryAllAPI](https://tryallapi.com) 一个 Key 调用 GPT-6.3 Astra / Claude Opus 5.6 / Gemini 等 278 个模型（OpenAI 兼容，`https://tryallapi.com/v1`）· [全模型实测汇总](https://xianyu110.github.io/tryallapi-hub/)

这几天，Clawdbot把整个科技圈都刷屏了。

就是这个胖逼小龙虾🦞。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjGQXdCP7aUib3cQlkpTFyqLfZaSVO4o5NQS3d8Jk8ibbau7T9kQSaBjhQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=0)图片

不过现在改名叫Moltbot了。

原因很简单：被Anthropic告了。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjqx5iaoMgY9LXotV1MC2wOJDAAKOlPx9rybb8T5ibjUKDgmiaU0SPV0y5w/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=1)图片

Anthropic觉得Clawdbot这名字太像Claude Code的延伸产品，要求改名。

真的，Anthropic你这家伙...

更离谱的是，因为Clawdbot太火，Mac Mini都被抢断货了。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnja8tNDxOKzJsPxichINVaYeE3ItWrTO5blKxldiakF44iafmZw227mThAw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=2)图片

无数人为了用它，疯狂买Mac Mini。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjS9JF49amtp28HEDnOjhY46ngsP8gvEhgdOicfXXcTU2hBKGfWdL1N9A/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=3)图片

我刚打开美团外卖，发现居然没货了？？？

![图片](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjap8HTd9Hniaub2a091xPPJJTgJeyQia0hF6GtLh30pDrtXMXVCR9uTxA/640?wx_fmt=jpeg&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=4)图片

------

## **为什么这么多人买Mac Mini？**

Clawdbot是个本地AI助手，权限极高，主动性极强。

它能：

- 直接改你本地文件
- 帮你炒股
- 处理邮件
- 干一切你让它干的事

官方定义：一个"在你自己设备上运行的个人AI助理"。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjOlmDGoykLv9oaBqy4vh8bicpwlldOVJdJA0fYw3osPm7f84qYTnNJaw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=5)图片

看着跟Claude Code有点像，但Claude Code因为名字，大家更把它当编程工具。

Clawdbot就没这个顾虑，定位更通用。

**但是！**

因为它是本地运行，权限极高，主动性又强，所以风险很大。

你随口一句话，它可能：

- 发个社死的朋友圈
- 把你文件删了
- 把你钱花完了

比如我今天在朋友圈看到的案例：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjqZM0vU7Pg6rZas9ibgBZ3xgkeXfEicFp9ibh2fBW9aRxS39R5zdiatEm3w/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=6)图片

这风险，绝大多数人承受不起。

所以大家选择两种做法：

1. 买台新电脑专门跑Clawdbot
2. 上云服务或虚拟机部署

后一种对大多数人来说太复杂了。

腾讯云倒是反应快，直接提供了一键服务：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnj6HATq8w1bL0ctDtukkZsQlXLXxMnibAUjWxpd5jSRYxCrDvtoRcQ8Eg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=7)图片

这时候，买台Mac Mini反而成了最简单的做法。

省心省力，还省电。

就是，得爆几千块钱...

不是一般人玩得起的。

**我的建议**：

如果你真的不在乎风险，或者就想在自己电脑上试试，完全没必要买Mac Mini。

一台很多年前的二手老电脑都能跑。

完全没必要给苹果交税。

我真觉得，Mac Mini这波热度有点不正常...

------

## **Clawdbot vs Claude Code**

Clawdbot大部分能力跟Claude Code一样，但有几个区别：

**1. 能接入聊天软件**

可以接入WhatsApp、Telegram、Discord。

国内有人把飞书接进去了，QQ方案我们也在试。

也就是说，你出门在外，给聊天软件发条消息，它就能在你本地电脑上操作。

用普通聊天软件当入口，太丝滑了。

**2. 有长期记忆**

记忆存在本地文件里，跟ChatGPT体验类似。

日常对话中，能用记忆搜索把相关内容捞回上下文。

跨会话积累更可控，也更容易理解和改造。

**3. 开源，能折腾**

能自己部署，背后能随便接自己喜欢的模型。

跟OpenCode有点像，也支持Skills。

再结合天时地利人和，还有大家对AI的焦虑。

于是，Clawdbot爆了。

Github上已经6万3的Star了，增长曲线极其离谱。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjYxOk7laha8AC8WeX3z8w5N6qiaJ8iaOc3DeaViay1dickVVKPqcdiadwqjQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=8)图片

------

## **开始安装**

部署这玩意，说简单也简单，说麻烦也麻烦。

Mac部署和Windows部署完全不是一个难度级别。

我这里教大家怎么装，以及如何接入飞书，让我们在国内也能玩起来。

**⚠️ 严重声明**：

这是我在公司放的测试笔记本。

**一定注意安全问题！**

**如无必要，不要在主力机安装！**

**一定要用备用机！**

这玩意权限很高，一定要悠着点。

如果你直接在主力机上跑，万一AI抽风执行个 `rm -rf /`，你电脑里的那点隐私和学习资料可全完了。

千万别到时候重要文件被删了然后来骂我...

------

## **第一步：安装Clawdbot**

一行命令就行，很简单。

下面的命令适用于Mac、Windows和Linux。

我这里选择Windows进行部署测试。

```
# Windows安装
iwr -useb https://molt.bot/install.ps1 | iex

# macOS / Linux / Ubuntu / Debian安装
curl -fsSL https://molt.bot/install.sh | bash -s -- --install-method git
```

**注意**：运行前要先装Node.js，得22版本以上，否则会报错。

然后你就能看到它开始安装了。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjkacjXh6jj7x8IiakjHWD3INzeYun4BYDEdthWD5jErZvY2MuL4OyIyg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=9)图片

安装好后，会出现这个：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjDibJl15Gx1DZvG9guQOzPpMNmJRuEXAFOgVD45iaZleoVH0ko8ysxU7A/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=10)图片

问你选yes还是no。

意思就是：我懂这大龙虾能力很强但风险极大，你确认继续吗？

只有选yes，才让你进行下一步。

选No，直接把进程关了。

也是非常的霸王条款...

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjbdOxsd730QUj7LKZDrGruFRicHicU7v5vEW360dL6IYwKDDKCib2emZuw/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=11)图片

选yes后，会看到一个选项：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjSzice5sJ5BJ2pwXphr9zd4ibtHBvSc3r1y06NJrskS3kQG71iawwWYERg/640?wx_fmt=png&from=appmsg&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=12)图片

第一个是快速启动，后续通过 `clawdbot configure` 配置信息。

第二个是先手动配置。

我们选第一个。

------

## **第二步：配置模型**

然后它会让你配置模型。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjfXrzFu92iboyFnchCCRSbIIMel4xNiaHB2BL1wicePmZ6lVoc6CDlIPNQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=13)图片

我是ChatGPT Pro会员，可以直接用Codex OAuth。

也就是把Codex的额度挂过来，跟OpenCode玩法一样。

OpenAI自己很支持这种做法，所以几乎没风险。

**⚠️ 注意**：千万别用Claude Max的额度！

Anthropic现在只准那个额度在Claude Code上用。

用Clawdbot授权可能直接被封号，X上已经有好多案例了。

你也可以选国产模型，比如MiniMax、Qwen、智谱。

**💡 推荐：使用第三方API中转服务**

如果你不想用官方API（需要魔法、价格贵、支付麻烦），可以用第三方API中转。

推荐：**https://tryallapi.com/**

**优势：**

- ✅ 国内直连，无需魔法
- ✅ 价格便宜，比官方便宜50%-70%
- ✅ 支持支付宝、微信支付
- ✅ 支持Claude、GPT、Gemini等多种模型
- ✅ 24小时稳定运行

**如何配置第三方API？**

**1. 注册并获取API Key**

- 访问：https://tryallapi.com/
- 注册账号并充值（建议先充10-20元测试）
- 在"API管理"页面创建API Key
- 复制保存你的API Key（格式：sk-xxxxx）

**2. 配置Clawdbot使用第三方API**

安装完成后，编辑配置文件：

```
# 打开配置文件
nano ~/.clawdbot/clawdbot.json
```

在配置文件中添加：

```
{
  "models": {
    "mode": "merge",
    "providers": {
      "maynor": {
        "baseUrl": "https://tryallapi.com",
        "apiKey": "sk-你的API密钥",
        "auth": "api-key",
        "api": "anthropic-messages",
        "models": [
          {
            "id": "claude-haiku-4-5-20251001",
            "name": "Claude Haiku 4.5",
            "reasoning": false,
            "input": ["text"],
            "cost": {
              "input": 0,
              "output": 0,
              "cacheRead": 0,
              "cacheWrite": 0
            },
            "contextWindow": 200000,
            "maxTokens": 8192
          }
        ]
      }
    }
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "maynor/claude-haiku-4-5-20251001"
      }
    }
  }
}
```

**3. 重启Gateway**

```
clawdbot gateway restart
```

**4. 验证配置**

打开Web UI，发送测试消息，查看右上角是否显示正确的模型名称。

**配置要点：**

- ⚠️ `baseUrl` 不要包含 `/v1` 后缀（SDK会自动添加）
- ⚠️ 模型ID格式必须是 `provider名称/模型ID`
- ⚠️ 使用 `mode: "merge"` 可以保留内置模型
- ⚠️ 配置后必须重启Gateway才能生效

**费用参考：**

- 简单对话：约 ¥5-10/月
- 文件处理：约 ¥15-30/月
- 代码生成：约 ¥30-60/月
- 重度使用：约 ¥150-300/月

------

**提醒一句**：

这玩意上下文工程做得奇差无比。

烧Token的速度是你难以想象的离谱。

我们有个小伙伴，用GLM-4.7跑了两天，直接烧了将近3000万Token...

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjM4ESFCH0L0Xc5s03XAnASqwV5qdEKTxwxcYFwCXWH45tCPgRwna2xQ/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=14)图片

不敢想象，要是换成Claude的API，估计得卖房才供得起这玩意24小时烧Token...

一个X的十几篇文章的爬虫任务，直接干没了100万Token。

真的，太离谱了。

------

## **第三步：选择频道**

配置好模型后，会让你选择聊天频道。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjV6bXmZKvibySnyDT6upJ41H0eQpWVQYnqH2yo6tLSZteMPPWyM5TP3Q/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=15)图片

这些全是海外的，我们用不了。

选择最后一个，直接跳过。

后面我会教你怎么用飞书来控制它。

------

## **第四步：配置Skills**

然后会问你要不要配置技能。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjJVVjNkddVicEM9uHcgAlMjA2vTicA26uOBL7CEvjhLfY8K5tichZia5E8g/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=16)图片

直接无脑Yes就行。

然后会让你选择用什么管理器安装。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjMEVllIT3ZjDsxkpDz84HLAVhwW4WstFgh2fCrUicicpgko4b0aAZwrAA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=17)图片

我一般用npm，装了Node.js就自动有npm命令了。

再然后，会给你一堆Skills：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnj7Iv8yFYCvMEE7KeSKpIS4u4QSLrTg03JaciatXMg02lx9KHbB0ia6Qkg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=18)图片

每个后面都有描述，你可以挑喜欢的装。

懒得挑，直接跳过也行，后续跟它对话也能装。

------

## **第五步：配置Hooks**

继续下一步，会问你要不要配置hooks。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjaK6s4ZvSAicf556BQb97wzlpeZcPbpSo2AFTNyCKlznMa06nSSVm1Sw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=19)图片

可以理解为三个插件：

**boot-md**：启动时自动加载一段markdown文本当默认引导内容。常用于把你的规则、偏好、项目背景在每次启动时塞进去。

**command-logger**：把你在Clawdbot里执行过的命令和关键操作记一份日志，方便排查问题和复盘。如果你比较在意隐私或不想留痕，就别开它。

**session-memory**：保存会话相关的状态或记忆，让它下次能延续上下文，体验会更连贯。

我建议都开，都非常实用。

------

## **第六步：启动Clawdbot**

终于，一切就绪！

用这个命令启动：

```
clawdbot gateway --verbose
```

然后你就能看到一串代码。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnj71qJXbwISTy3G39qtRUsSDVkafvMr9JiaWXxtF0yQ6oWZadPqEibibBFg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=20)图片

一般端口默认是18789，所以你可以直接访问：

```
http://127.0.0.1:18789/chat
```

然后就能看到亲切的小龙虾界面了！

------

## **第七步：接入飞书（重点！）**

我相信所有人，肯定都想在手机端或别的聊天软件里用。

这才是它最大的魅力。

在国内，现在最容易接进去的，就是飞书。

因为飞书的机器人，刚好跟这玩意非常吻合。

有个大佬做了飞书连接Clawdbot的项目：

https://github.com/m1heng/Clawdbot-feishu

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjuAAicC4hHEUIoAqKGhFn32uYJU0ZlWoapyl1v77Ls0iaLSHMJIuHnUew/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=21)图片

**我的第一次尝试：失败**

说实话，我对着GitHub上那个飞书插件项目的说明，一步步手动配置。

结果，我对着屏幕修了整整一两个小时的Bug。

给人都整麻了，一直报错、一直安装失败...

![图片](https://mmbiz.qpic.cn/sz_mmbiz_jpg/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjJmvib94cYgmy8JvibwxnBoPWjDNMXExCibCialFRnCBNNicXFStlzYyv50w/640?wx_fmt=jpeg&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=22)图片

我当时都快疯了。

**我的第二次尝试：成功**

突然一想，不对啊，我个呆逼。

我不是装了Clawdbot吗，不是很屌吗，让它自己装啊！

我在这修个屁。

于是我大手一挥，直接在WebUI输入：

```
给我安装 clawdbot plugins install @m1heng-clawd/feishu 这个命令
```

然后...

它居然真的给自己装好了！

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjrIz0ic92FTXdcAlRyzS0Kjfj3NoSiabw2ibpKyKRukjF3SH0b0WphxHRw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=23)图片

那我刚才那一两个小时的折腾，到底算什么...

------

## **配置飞书机器人**

它说装好后，还需要去飞书开放平台（open.feishu.cn）建个应用。

把App ID和App Secret记下来，接下来要用。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjdhXDmBQCc04QmUiapBUV0KtuMwSWdkIlRld86y9Zx0xAI7QiaFgbz0Uw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=24)图片

然后最骚的操作来了...

你直接在对话框中发送自己的App ID和App Secret给它。

没错，它会自己看着办，把剩下的配置全给你搞定。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjEIUD0gB6DkYVKu1oLcJH11eYP0SBepuEnXrWZHia16HQZ2iaSiaKDkKnA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=25)图片

真的，爽到爆炸。

------

## **飞书开放平台设置**

然后就是飞书开放平台自己的一些设置了。

这个就不太好上AI了，而且也不复杂。

大家先把机器人加入进去：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjRDthJcVrv869TeYAHcNewibsdxobynNQGXnfGNQ9ypMkqd53RBEgqIg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=26)图片

接下来开启一些必要的权限，GitHub中作者也有讲到：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjWQnMKQN6NEDQMibZS4lKn8RTCCdibsnd5YO1RpLmibKd6C7mx7bp9ER2g/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=27)图片

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjSxv2gZkLBBBmeaFHMGsAeJOtOMf8DDg9mhQF27CrtmH6U0ts0iaicppw/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=28)图片

然后，把下面这些也都配置上：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjTF1aOYMZFqpUX1mngB9P8An8TWFnoz7FwbeKAN6uic2Gxefyc3UGkTg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=29)图片

最后，一切大功告成！

然后你就进行发布：

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjwFQZibMus0yBibeRnbwT3VjUSswGIzibGgHqRyC2icb63OotsrpaGYSQZg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=30)图片

就可以在飞书里面，跟它畅聊了。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjC7a5xeDSG3icPKCEOICW0vLicA5qV9b4H0Jcqc8IrU2947XczK9GvyTA/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=31)图片

------

## **实际使用体验**

配置完后，因为是测试机，其实没啥文件。

我就随手试了一个非常现实的场景。

就是我们公司报销发票，需要把发票内容填进一个Excel表格模板里。

以前很多人对着屏幕一张张填，其实挺呆逼的。

现在，只需在飞书给它下个令。

它便会在后台一顿操作：

- 打开本地文件
- 读取内容
- 自动填充Excel

一眨眼的功夫，活儿干完了。

虽说干得有点糙，但有那味了。

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnjczr4Gc8JuE1BzYVQ1A7g8GdDWKfibwx8BrwOOias9BpRrNdV73ibwJn3A/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=32)图片

![图片](https://mmbiz.qpic.cn/sz_mmbiz_png/CicCuQbJHxpyuWIa0sSHhHYFrrHNWEXnj1Eb7knBmoEMURO2TxtyibmZ3edfPo1YnHj1JtHul1bPEJfiapJEsknibg/640?wx_fmt=png&from=appmsg&watermark=1&tp=webp&wxfrom=5&wx_lazy=1#imgIndex=33)图片

非常有意思。

这台电脑我就一直放在那，也没打算关机。

晚上回了家，我还是可以用手机上飞书，来对它进行遥控。

还是相当好玩的。

------

## **我的真实感受**

说实话，Clawdbot的火爆，其实是大家对AI进场干活的一种极度渴望。

所以我现在对Clawdbot的态度，其实很矛盾。

因为，安全是一笔账。

它可以帮你干活，也可能在你走神的时候，顺手把什么东西改了或删了。

你甚至可能根本发现不了。

当某一天你突然发现的时候，那一刻，你一定会血涌上头，然后大喊一句：

我草XX，你个XX！！？？

但我其实既想劝你悠着点，也想说一句：

这种对未知世界的好奇，真的很有意思。

如果你是那种对新东西很有好奇心、愿意拿一台闲置电脑当实验田的人，这种究极主动性的本地Agent体验一次，绝对会刷新你对AI的想象边界。

它可能现在在你看来，会有点冒犯。

但，未来我们理想中的Agent，不就是这样吗。

只是准确性和容错率的不同罢了。

特别是当你躺在床上，突然想起了一个事，打开手机，再打开飞书或者QQ，甚至未来有可能是微信，然后发一句消息。

对面那个Clawdbot，就开始矜矜业业的干活了。

这种感觉，真的很上头，也很魔幻。

------

## **我真正想说的**

你在把钥匙交出去之前，一定要先想好：

这把钥匙，究竟希望它开的是哪扇门。

就像你家里的管家或者阿姨一样。

厨房、客厅、衣帽间啥的，可能会给他开放。

但是最私密的卧室，甚至是你真正的私人空间，你会放心的把钥匙交给他们吗。

难说。

所以用AI也是一样。

Clawdbot确实蛮有意思，也很上头。

但，一定要想清楚，想清楚，到底要把什么交出去。

这其实看的，也是你真正的管理、还有用人的能力。

在想清楚之后，也愿我们，对世界永远保持好奇。
