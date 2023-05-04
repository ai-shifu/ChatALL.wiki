为 ChatALL 增加新的 AI 对话机器人，最简单情况只需要三步：

1. 在 `src/bots/`，复制 `TemplateBot.js` 创建一个 `XXXXBot.js` 文件
2. 在 `XXXXBot.js` 中实现 `_sendPrompt()`
3. 把对 `XXXXBot.js` 的引用添加到 `src/App.vue` 中

下面开始一步步介绍。假定已经 clone 了最新代码。

## Hello world!

假定你要支持的 AI 大模型叫「KnowNothing」，那么按以下步骤可以快速跑起一个 Hello world。

### 第一步：用模板创建 js 文件

在 `src/bots/`，复制 `TemplateBot.js` 创建一个 `KnowNothingBot.js` 文件。

### 第二步：修改 js 文件

修改 `KnowNothingBot.js` 的类名和前两个成员变量的初始值如下：
```JavaScript
export default class KnowNothingBot extends Bot {
  static _brandId = "KnowNothing"; // Brand id of the bot, should be unique. Used in i18n.
  static _className = "KnowNothingBot"; // Class name of the bot
  ...
```
### 第三步：让代码生效

修改 `src/App.vue`，找到如下代码：

```JavaScript
// Bots
import ChatGPT35Bot from "./bots/ChatGPT35Bot";
import ChatGPT4Bot from "./bots/ChatGPT4Bot";
import BingChatPreciseBot from "./bots/BingChatPreciseBot";
import BingChatBalancedBot from "./bots/BingChatBalancedBot";
import BingChatCreativeBot from "./bots/BingChatCreativeBot";
import SparkBot from "./bots/SparkBot";
import BardBot from "./bots/BardBot";
import OpenAIAPI35Bot from "./bots/OpenAIAPI35Bot";
import OpenAIAPI4Bot from "./bots/OpenAIAPI4Bot";
import MOSSBot from "./bots/MOSSBot";
import WenxinQianfanBot from './bots/WenxinQianfanBot';
```

任意位置增加一行：

```JavaScript
import KnowNothingBot from './bots/KnowNothingBot';
```

再找到：

```JavaScript
bots: [
  ChatGPT35Bot.getInstance(),
  ChatGPT4Bot.getInstance(),
  OpenAIAPI35Bot.getInstance(),
  OpenAIAPI4Bot.getInstance(),
  BingChatCreativeBot.getInstance(),
  BingChatBalancedBot.getInstance(),
  BingChatPreciseBot.getInstance(),
  WenxinQianfanBot.getInstance(),
  SparkBot.getInstance(),
  MOSSBot.getInstance(),
  BardBot.getInstance(),
],
```

把你的 Bot 放进去。注意，这里对各个 Bot 的引用顺序，决定了它们在图标栏出现的顺序。比如，你希望你的 Bot 在 ChatGPT 和 Bing Chat 之间，那么：

```JavaScript
bots: [
  ChatGPT35Bot.getInstance(),
  ChatGPT4Bot.getInstance(),
  KnowNothingBot.getInstance(),  // You are here
  OpenAIAPI35Bot.getInstance(),
  OpenAIAPI4Bot.getInstance(),
  ...
],
```

### 第四步：运行

是的，hello world 已经完成了。在项目目录下，执行下面命令（假定你已经安装了 npm）：

```bash
npm install
npm run electron:serve
```

图标栏里看到它了吗？选择它，然后发个消息试试吧！

