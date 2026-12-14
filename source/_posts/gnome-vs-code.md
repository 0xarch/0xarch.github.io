---
title: "为什么 GNOME 的竞品是 VSCode"
date: "2026-10-31"
tags:
  - "Linux"
categories:
  - "随笔"
---
The Only IDE you need - GNOME.

<!--more-->

> 观前提醒：本文使用了基于概率的自然语言生成模型进行辅助。

## 前言

本文中的 GNOME 一概指 GNOME 3+ 。

笔者假定您具有对 GNOME 的充分了解。若您不了解，可通过 [GNOME官方网站](https://gnome.org) 或其他渠道了解。

标题所提出的这个判断的核心不在于 GNOME 是否提供了代码编辑能力而是 GNOME 如何处理 `统一/多样` `核心/外围` `设计者/用户` 这三组关系。

VSCode 切割的很简单：核心保持(相对的)极简并让一切多样性由扩展承担。

GNOME 最近十年的演进中完全复刻了这套逻辑。GNOME 与 VSCode 的主要区别在于它的目标对象是整个桌面体验而不是代码工作流。

## 设计固化

[Stop Theming My App](https://stopthemingmy.app/) 网站是理解 GNOME 公开项目私有化的关键。

这个所谓的公开信明确主张说，应用应当运行在它们被设计和测试过的上游样式表、图标和字体之下，而不应被发行版或用户的主题所改变，这就是他们做 libadwaita 的原因，你没法再改变应用的外观和感觉了，没法让GTK应用跟着桌面走了，没法阻止GNOME的面向触摸屏压根不考虑桌面的傻逼HIG产出的框架在你的系统里亭亭玉立了。于是 Linux Mint 开发者为此专门分叉了 libadwaita 并推出 libAdapta 来恢复主题支持，你可以在 Linux Mint 上重新享受部分一致的桌面体验，目前仅限窗口红绿灯。

然而实际上即使是 libadwaita 应用也会读取系统的自定义图标包然后应用。暂时不知道这是为什么，毕竟你都给CSS编码了竟然没有给 Adwaita 图标编码进去，难道 Adwaita 图标不符合规范？

VSCode 在这方面基本上是相同的，
VSCode 扩展要求 `--vscode-...` CSS 变量、标准 Codicons，并匹配编辑器的字体和间距，目的是让扩展看起来像 VSCode 本身长出来的东西而不是嵌入 VSCode 的一个网站。实际上你自己写东西遵不遵守无所谓这是 Electron。

在逻辑上这两个东西是完全相同的，也就是外观一致性是平台而不是用户，不是主题，不是任何下游。
在 GNOME 里这个所谓的外观一致性的适用范围是GTK平台、基于GTK平台的软件。
那 Qt 呢？没有。GNOME 没有任何 Qt 主题服务，你要给 Qt 进行一些2026年的主题操作比如亮暗色切换，你就得在 GNOME 里跑一个 KDE 服务，用 `plasma-integration` 让你的 Qt 使用主题。

即使这样你也不能让应用统一因为 GNOME 根本没有他妈的提供什么面向 Qt 的 libadwaita 主题，你只能忍受这一点，GNOME 根本不考虑用户会用 GTK 以外的框架的应用。而应用是下面要讲的点，讲完你就知道为什么所有用户都需要在 GNOME 下使用非 GTK 应用。

## 应用功能单一

这个 [GNOME HIG](https://developer.gnome.org/hig/) 的设计原则中写的是：最好的应用只做一件事，并且把它做好。
抵制试图做一个适合所有人、所有情境的应用的冲动。聚焦于一种情境，一种体验类型。

> The best apps do one thing and do it well. Often this requires having insight into the goals of your app, not just in functional terms but also how it will be used and fit into peoples’ lives. The principle of simplicity applies to each view and element of your app, as well as the app as a whole.
> 
> * Resist the pull to try and make an app that suits all people in all situations. Focus on one situation, one type of experience.
> * Don’t overwhelm people with too many elements at once. Use progressive disclosure and navigation structures to provide a guided experience.
> * Frequently used actions should be close at hand, with less important actions being further away.

举几个中道崩殂的例子：
Fractal 曾被计划拆分为面向小群体聊天的应用和面向大型 IRC 式房间的应用；
GNOME Crosswords 本身被描述为“实际上是两个应用”，一个是填字游戏，一个是编辑器。

作者今天写的时候惊奇地发现 [GNOME 应用](https://apps.gnome.org/) 里已经没有这两个应用了尽管其仍然在维护。
也许是因为没有按照准则拆分导致被 GNOME 踹出去了。

这个傻逼设计准则就是为什么 GNOME Circle 看上去有一大堆生态应用但实际上没什么用的原因。
相比于 KDE 的生态，GNOME 生态中单个应用的含水量平均高达 90% 。

如果以 [GNOME 自己标榜的地位](#附-gnome-官网都说了些什么)来看， GNOME 的这种原子应用的设计理念在绝大多数工作场景下都不适用，是纯累赘，拖累工作流，不适合任何生产环境。

GNOME Circle 中的大部分软件都非常*精准*地遵守了这些准则，比如：

* Bibliotecta 可以阅读 GNOME 文档
* Binary 可以转换数字进制
* Bustle 可以查看 D-Bus 活动
* Lorem 可以生成乱数假文

加上几个 GNOME 官方应用：

* D-Spy 可以分析 D-Bus 连接
* Manuals 可以阅读本地文档

可能也许实际上在大部分情况下，用户会期望这些功能都会他妈的打包放进一个比如叫 GNOME Dev Toolbox 的应用而不是用到的时候先在应用网格里翻找一下还要记得哪个名字哪个图标的应用是干什么的。然后实际上可能这才占他妈的一个合理的 Dev Toolbox 的功能的 1%。 

当然你也可以直接使用 GNOME 官方推出的超级 IDE [地精工人](https://apps.gnome.org/zh-CN/Builder/) 或者类似的产品来一步到位地工作。
不过 libadwaita 显然和 Builder 之类巨无霸天生不合因为 libadwaita 几乎完全没有高密度控件，此时下拉菜单就变成了：

<div style="display: flex; gap: .5rem; flex-wrap: wrap">

![承受了生命不可承受之重的运行按钮的下拉菜单](./asset/gnome-builder.png)

![承受了生命不可承受之重的运行按钮的下拉菜单](./asset/gnome-builder-2.png)

</div>

*承受了生命不可承受之重的运行按钮的下拉菜单。这个菜单里共计有上百个选项*

然后你可以用这个工人写一个应用比如打开之后唯一的作用是展示皮亚诺公理的内容，然后你可以给他起个名比如叫 `Peanos`,`Penis` 
然后就可以直接投稿到 GNOME Circle 上了尽管你写 `AboutWindow` 的代码量和主要界面代码量一样多。

非常令人震撼的是 VSCode 也是这么决策的，VSCode 团队被描述为刻意选择一个非常节制而平衡的定位就是他们只提供编辑器+代码理解+调试，
大部分针对特定语言和技术的功能由第三方插件提供。

那么实际上，一个桌面生态把每个细微功能都拆成不同的应用和一个编辑器把语言支持调试器版本控制界面拆成不同的扩展在功能哲学上是同一种操作，核心不承担完整工作流只提供插槽和基础体验，具体多样情境化则有外部按需扩展。

实际上这个哲学是非常先进的毕竟你只需要**设计并实现一个足够优秀足够可拓展的核心**就可以胜任几乎所有工作，比如作者曾经写的静态网站生成器甚至可以依靠扩展自动抓取新闻，调用AI，生成批量泔水文章。但很明显 GNOME 在核心优秀和可拓展这一块可能连PS/2插口都比不过。这是下文要拆解的问题。

## 设计界面大拆大改

关于为什么 GNOME 要移除托盘支持可以先阅读 [这篇文章](https://salivity.github.io/gnome/article/why-gnome-hig-discourages-system-tray-icons) 。

这一设计决策的后果就是所有的传统后台应用（比如QQ、微信、邮件客户端，以及输入法）一关闭就跟他妈原地飞升了一样你根本找不到他，于是被 GNOME 淬毒的用户和下游厂商不得不通过扩展来恢复基础功能比如 Ubuntu 就在他们的风味 GNOME 桌面里集成了一个托盘扩展。

尽管工作区在默认状态下也许不需要承担显示所有正在运行的应用的功能因为这是概览的职责，
但 GNOME 的概览也没有保留什么方法可以让你在不添加扩展的情况下看到托盘，托盘这个东西在原生 GNOME 里就是一个完全不存在的东西。
所以更实际地说这一变更反而破坏了 GNOME 的设计。

所以 GNOME 后来端上来了一个 Flatpak 后台应用列表组件来替代这个托盘。但显然并不是所有 GNOME 用户都使用 [GNOME OS](https://os.gnome.org) 这类唯一包管理是 Flatpak 的发行版，但 GNOME 开发者似乎是这么认为的。至少笔者觉得在他妈 GNOME 60 之前托盘都不会再次出现在原生 GNOME 里。

然后作者并不认为在桌面的什么工具栏或者菜单栏之类的边缘位置上加上任何东西哪怕被认为是花里胡哨的都不会非常影响你的工作，毕竟你工作的时候大概是注视着屏幕的主要部分而不是盯着菜单栏像个偷窥狂一样对着状态栏上的彩色托盘小图标发癫。
除非你的菜单栏和你的工作窗口一样大。

Linus Torvalds 曾因为设计原因专门批评过 GNOME 3 然后从 GNOME 2 直接换成了 Xfce 而不是 GNOME 3 ：

> "While you are at it, could you also fork gnome, and support a gnome-2 environment?"
> 
> "I want my sane interfaces back. I have yet to meet anybody who likes the unholy mess that is gnome-3."
> 
> "It's not that I have rendering problems with gnome3 (although I do have those too). It's that the user experience of Gnome3 even without rendering problems is unacceptable."
> 
> "Why can't I have shortcuts on my desktop? Why can't I have the expose functionality? Wobbly windows? Why does anybody sane think that it's a good idea to have that 'go to the crazy "activities"' menu mode?"
>
> "(Xfce is) a huge step up from gnome3. Really."

这个批评一直到现在 GNOME 已经出到版本 51 依旧是有效的，如果你把 GNOME 3 和 GNOME 51 放在一起对比并忽略时代导致的控件风格差异之类的，他们的 UI/UX 是完全相同的，没有任何主要差异，也没有任何能让你使用更便捷的修改。

在这个设计上，GNOME 和 VSCode 的方向是一致的，工作区是工作区而不是仪表盘，不是调色盘，不是冲刺盘。工作区唯一目标就是工作，就是当前应用里的工作，这里 GNOME 和 VSCode 共享同一种注意力理论，只不过 GNOME 错误地把这个理论搬到了桌面环境里。

VSCode 也有很多这类设计但它是可以配置的。你当然可以在 VSCode 里关闭各种各样的状态栏和面板之类的只剩一个编辑界面，但你也可以不关闭。

而在 GNOME 你想恢复托盘功能？那对不起，**快滚去用扩展吧！**

## 隐藏外围功能

GNOME 自带的设置简陋无比， GNOME 开发者认为这是一种分层，
没有能力的用户通常也不需要修改那些高级设置项，而有能力的用户自有办法。
但你连个字体甚至光标偏好都不让用户改是不是过分了。他妈的任何一个 GNOME 用户在美化完 GNOME 后都能立刻变成命令行大师。

所以这一部分 GNOME 的问题在于它缺乏用户真正关心的配置，他背后的原则是相信 GNOME 设计哲学，
不要试图改变它，一旦 GNOME Tweaks 这类工具允许改变那么这个原则就被打破了，GNOME 就立刻变的无比诡异了不能用了，用户就要吃到屎了。实际上用户走出 GNOME 发现空气里其实没有屎味。

> 笔者很想在这里放一首《我相信》但是主题没有音乐播放器。

GNOME 扩展也有同样的问题。首先你要有一个浏览器来访问 GNOME 插件商店，然后你需要一个 `gnome-browser-connector` 的神秘程序来让浏览器扩展可以与 GNOME 通信，然后你才能安装插件。另外如果你想管理插件设置，要么从插件商店里进入（为什么插件商店还要负责设置？这其实不符合上文提到的设计哲学）要么再单独安装一个插件管理器，否则你就只能捏着鼻子用 dconf 改了。

那么再对比 VSCode ， VSCode 也进行这种分层策略，图形化设置界面呈现的是常用选项，什么活动栏状态栏小地图行内提示等高级设置只能手动修改 `settings.json` ，扩展的获取也同样依赖一个外部的 Marketplace 但不同的是你不用再加一个什么浏览器而是直接在 VSCode 里下载安装配置你的扩展。

逻辑上 VSCode 和 GNOME 的设计相同。但为什么 VSCode 的风评没有这么烂呢？笔者认为是 VSCode 的用户群体对此有更高的容忍度毕竟编辑 JSON 在 VSCode 里听起来比较正常，而 GNOME 把同样的模式施加给普通桌面用户无疑是傻逼决策，因为并不是所有 GNOME 用户都是开发者，不是所有 GNOME 用户都有充足的知识储备，不是所有 GNOME 用户都喜欢吃屎。这就好比一个物化生考生报了物化生和一个政史地考生也报了物化生，那你要么捏着鼻子半年内重学要么备战下一年了。

## 社区边缘化

本文借用日料中的“Omakase”（お任せ）来解释 GNOME 的姿态：设计者替用户做出选择，用户被邀请信任并接受而不是参与定义。

但就表现而言，如果让 GNOME 去当那个日料大厨那不出 1 普朗克时间 GNOME 就会被客户从窗户踹出去，在地上滚半圈然后被之前的客户踹回店里，因为他的治理方式可能要叫 Omakasitler (主厨希特勒) 。

GNOME 的设计使命实际上是一种控制 GNOME 计算宇宙的欲望， GNOME 通过推广项目、持续论证和意识形态邀请来维系其宏大愿景。GNOME HIG 中的减少用户努力原则要求如果某件事可以自动完成，就自动完成它，其合理的延伸正是减少用户需要做出的选择，包括减少用户被允许做出的选择。但这是合理的，而不是说，啊我们这个 HIG 说要减少用户的选择啊，所以你不用选字体我们替你选了，你不用选鼠标我们替你选了，那笔者他妈的在这里帮助用户选桌面，你就选 KDE ，不用换，不用考虑 GNOME，不用吃屎，笔者替你选了。这套理念只能在 Windows 上行得通毕竟真正需要你手把手喂的小白痴压根不会来用 Linux 发行版。

VSCode 的模式是：核心团队替用户决定了什么是编辑器该做的事然后把编辑器不该做的事全部推给扩展。
但 VSCode 的扩展生态至少在名义上保持开放。任何人都可以写扩展，没有什么设计哲学审查，也不会因为版本变更炸掉所有的插件。这就是下面的问题，

GNOME 的问题在于它在采用 Omakase 姿态的同时并没有能为被它推到外围的社区提供一个稳定的参与方式。

[GNOME 长期不提供稳定的扩展 API 于是扩展不得不通过 monkey-patch 直接修改 Shell 代码](https://gjs.guide/extensions/overview/updates-and-breakage.html#why-extensions-break)，理由是所谓的扩展开发者自由，
那么后果呢？后果是每次 GNOME 版本更新都会大面积炸掉扩展，
炸掉你所有的扩展即便这些扩展压根没有问题，完全可以运行在新版本上但你就是得他妈的给他metadata更新一下，
告诉 GNOME 诶我这个扩展可以跑在新版本上，我知道扩展可以跑在新版本上，你可以知道扩展可以跑在新版本上了。
所以现在 GNOME 的扩展市场就像放射性同位素一样[平均一年坏掉一半](https://programming.dev/post/36812131)，即使这坏掉的一半里有80%都仍然可以正常使用。

> 如果你不太能想到这种修改方式的难度可以类比于一边开车一边换轮胎、一边跑步一边睡觉、一边打游戏一边学习。

于是 Omakase 变成了 Omakasitler，GNOME 把产品端给社区，但是社区既不能改菜单也不能给厨房递一张新菜谱更别提参与做菜。极端的来说这就是独裁统治，这是典型的给你用你就用。

VSCode 证明了一个平台可以靠极简核心和外部扩展获得巨大成功，但它的扩展接口是受控的，是文档化的，是有规则的，
GNOME 吸取了这个模式的理念，扩展治理上长期停留在非正式的依赖志愿者善意的吸血状态，而且还在不断地消耗志愿者的耐心和精力。

## 总结

以上就是为什么 GNOME 的竞品是 VSCode 的证明。
简单的说，GNOME 中的“应用”正在变成独立的功能单元，它们之间的工作流衔接（通知、状态、后台任务、跨应用导航等）被交给桌面或者扩展以及用户本身。
VSCode 则把语言智能、调试、测试、版本控制界面等附加功能全部外包给语言服务器和扩展，核心只保留编辑器和协议。
两者都把自身定位为一个运行时容器而不是一个完整的的集成环境。

如果你把 GNOME 当成一个 IDE ，那它还算过关。如果你把 GNOME 当成一个桌面环境，那它是毫无疑问的烂，是毫无疑问的狂野震撼大狗屎。
毕竟 GNOME 里唯一一个还算说得过去的跨应用衔接就是剪切板因为剪切板支持是 Wayland 协议的一部分。
而且你要是想要什么剪切板管理或者历史记录的话，那对不起，**快滚去用扩展吧！**

## 附: GNOME 官网都说了些什么

本节不是正文，是因为作者查找资料时不小心翻到了 GNOME 官网导致睾丸被吓爆一颗于是创作的。

本节建议阅读时参照 [GNOME官方网站](https://gnome.org) 进行对照。

首先 GNOME 官网打开第一句是“一个适用于每个人的独立计算平台”。然后这句话完全是狗屎因为他是软件而不是什么笔记本电脑或者工作站之类的。

然后往下滑是一个“一种更优雅使用您计算机的方式”：

> 按下 Super 键 在任何时候获得概览，切换或启动应用，搜索您计算机上的任何东西。像魔法一样。

我操难道 2026 年还有什么桌面环境或者操作系统没有一个概览吗？这是卖点吗？显然首先 GNOME 假定了他们的用户可能是第一次使用智能电子设备。

再往下滑是一个“喘息的空间”：

> 按您的需要将工作分布到多个工作区。

我操难道 2026 年还有什么桌面环境或者操作系统没有工作区吗？这是卖点吗？显然 GNOME 又一次假定了他们的用户可能是第一次使用智能电子设备。

最后是一个“开箱即用”和“生态系统”：

> GNOME 带着用于您所有计算所需的应用而来。它们简约且一致，因此一旦您熟悉了其中一个就会感觉其他也很熟悉且直观。

这句话的后半句是真的而前半句则取决于发行版。
当然绝大多数预装有桌面环境包括KDE的发行版都恨不得把桌面环境生态里的所有应用都塞进去就好像甲方觉得应用不够大于是乙方往里塞猫和老鼠一样。

当然实际上如果你是开发者那么还有一个“参与贡献”不过实际上可能没有任何人类会主动参与贡献。详情见 [社区边缘化](#社区边缘化)。
