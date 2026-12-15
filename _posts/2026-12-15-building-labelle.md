---
layout: post
title: 在云层底下，为自己盖一间小房子
title_en: "Home-Cooked Software, and the End of Staying in Your Lane"
date: 2026-12-15
category: Writing
topic: ai-building
excerpt: 一件袖笼窄了半寸的成衣，照样穿得出门，只是每次抬手，肩头自己知道。一个下午，两三个小时，我用 Vibe Coding 把日常用到的语音工具 Typeless 重新做了一遍，给它取名 LaBelle。也是这个下午，我第一次真切感到：人走出单一职业的盒子之后，主体性会变得有多厚实。
excerpt_en: After years in fashion design, I spent an afternoon vibe coding my own native Mac voice tool, LaBelle, instead of upgrading another noisy subscription. What stayed with me wasn't the app itself, but how much wider personal agency becomes once you stop staying in one lane.
cover: /assets/images/posts/2026-12-15-building-labelle/cover.jpg
image:
  path: /assets/images/posts/2026-12-15-building-labelle/cover.jpg
  alt: A small pink house standing quietly on a green hill beneath an enormous cloud
spacing: relaxed
---

### 在云层底下，为自己盖一间小房子

做服装的人，对「差一点点」格外敏感。

一件成衣，袖笼窄了半寸，或者驳头翻折的弧度生硬了一分，照样穿得出门，外人也看不出什么。只是每次抬手，肩头自己知道。

我们每天在电脑里租用的软件，大多也是这个样子。

下午我在桌前整理一堆零散的想法，话密、思绪跳得快，手指敲键盘总慢半拍。平时顺手用的语音工具叫 **Typeless**，中英混说听得准，也会把口语理成能直接发出去的句子。唯一扫兴的，是免费额度像出租车计价器一样在左下角往下掉，旁边还常年贴着升级按钮、邀请返现、耳机广告。

明明是来安静说几句话的，屋子里却总有人往你手里塞传单。

手头正需要大量结构化的表达，我盯着屏幕发了一会儿呆：既然平时也常做 Vibe Coding，干脆把 Typeless 照着自己的手型重做一遍？没有字数限额，想说多久就说多久，整个桌面只留我顺眼的东西。

说干就干。我原本以为至少要折腾上几天。

结果两三个小时以后，它已经安安静静躺在我的 Mac 应用程序里了。

---

![从雪白的云隙中伸向晴空的手](/assets/images/posts/2026-12-15-building-labelle/sky-hand.jpg)

如果屏幕前的你也曾对 Vibe Coding 心痒过，大抵会在下一秒自己把自己劝退。

不是不想做，是怕做到一半卡死在半路。权限打不开怎么办，麦克风没声音怎么办，忙活半天做出一个灰头土脸的半成品，用两天又灰溜溜回到老工具里，那才叫白费工夫。

说实话，这两三个小时一点也不像网上传的那样「三分钟一键生成」。

第一版装好，双击图标，屏幕纹丝不动。

窗口终于弹出来了，对着电脑说了半分钟，录音文件里是一片空白。

声音通了，系统权限里的蓝色开关明明开着，可只要关掉主窗口切去别的软件，按键就像敲在湿棉花上，毫无回响。翻到底层日志才弄明白：系统认的还是旧版本的指纹，面子上亮着绿灯，暗地里一直拦着门。

换了云端接口，先报 404；接通了，吐出来满屏繁体字；改回简体了，又把我所有犹豫时的「呃」「嗯」原样抄了一遍。

搁在以前，大概卡在第二步我就合上电脑去喝茶了。

但因为这是我自己每天要用的东西，我没有绕开。出了错就截一张图扔给 AI，说清楚我点了哪里、哪一处不对劲。它去查代码、翻日志，我只管站在使用者的位置上挑刺。

写到这里，倒真要感叹一句：这一年多里，AI 往前跑的速度，快得几乎让人来不及眨眼。

一个没有写过一行 Swift 的服装设计师，借着清晰的需求和一次次把关，真的在午后两三个小时里，磨出了一个每天都能用、而且顺手得不像话的桌面原生应用。

我给它取名叫 **LaBelle**，从我自己的名字 Annabelle 里拆了后半截下来。既然是自己穿的衣裳，总该缝上自己的水洗标。

---

![蓝色织物纹理上的白云](/assets/images/posts/2026-12-15-building-labelle/fabric-clouds.jpg)

软件跑通之后，才真正轮到我上场。

最初排出来的界面，端端正正，像一本摊开的纸质画册，不像一只每天在 Mac 桌面上来去无声的工具。我们把它拆了，换成苹果原生那种清冷通透的磨砂玻璃。

后来我想在录音圆点里放一点自己喜欢的芭比粉。结果粉色顺着按钮边框、侧栏图标、点击焦点一路漫开来，整块玻璃瞬间甜得发腻，倒失了分寸。

我让它把多余的粉全部收回去。九十九分留给克制的黑白灰玻璃，只留一分高定芭比粉，藏在最小的那颗呼吸光点里。

录音的时候，屏幕下方会浮出一枚小小的黑色胶囊。最初右边挂着一个走动的计时器：`0:25`、`0:26`、`0:27`。

我试着说了两句，立刻叫停。

那串跳动的数字挂在眼底下，倒像有人掐着秒表站在你桌边催着交卷。一个陪人整理思路的工具，不该制造压迫感。

为了胶囊里那一点微弱的动效，我们前前后后磨了七八版。最初的波形太像病房里的心电图；换成光球，算法出了岔子，在屏幕底下神经质地发抖；做成圆形水波纹按钮，中间一颗柔粉圆点套一圈红晕，怎么看都叫人哭笑不得；等到把四个款式并排摆在设置里，又发现前三个是模糊的雾团，第四个是 B&O 式的精密银环，像是两家工坊拼出来的货。

最后我们把四款全部收进了同一套精密声学表盘里。停顿思考时，是一片安静的留白；开口重读时，微细的银光与粉弧跟着语调轻轻起伏。按住它，还能拖到屏幕任何一个角落，不挡字，也不抢眼神。

---

做成 LaBelle 这件事本身，当然让人痛快。但让我晚上静下来还反复回味的，其实是它背后的那层体悟。

过去很长一段时间，社会习惯给每个人发一只尺码固定的盒子。

学设计的，就老老实实待在审美和画图里；写代码是另一层楼的事；谈商业、算账、做增长，又是另一张桌子上的人。久而久之，我们自己也信了这套分工，遇到盒子外面的事，第一反应就是「那不是我擅长的」「我做不了」。

可今天这短短两三个小时，把我心里那道无形的隔断墙敲松了一块。

我想，在这个阶段，我们真的该试着打破那套旧框架了。

如果你原本是一个跨领域的人，或者你愿意花一点笨功夫，把不同行当的底层逻辑都系统地摸一摸——做设计的不只看构图和配色，也愿意去懂一点工程的运行方式、去琢磨商业化到底怎么闭环、去体会一个普通用户面对界面时的细微情绪——你会发现，**一个人的「主体性」会实实在在地厚起来**。

你不再是被某个工种框住的一颗螺丝，也不必永远等着别人替你立项、替你开发、替你批准一个工具该长什么样。

懂得越多，手里的材料就越丰盛；能做的事情越宽，人就越不容易被眼前的焦虑困住。不是为了什么宏大的头衔，仅仅是因为——你终于可以顺着自己的好奇心，把边界往外再推一寸，做出更多真正有趣、也真正忠于自己的东西。

---

![珍珠椭圆形画框望向平静海面上的白帆](/assets/images/posts/2026-12-15-building-labelle/pearl-frame.jpg)

这篇文字的起稿，是我关掉 LaBelle 主窗口，在空白页面里轻按右边的 Option 键，对着空气慢慢讲完，再看着句子自己落到光标处的。

它现在待在我的桌面角落里，占着极小的一寸地方。有自己的名字，有记录字数与节奏的账本，也安安静静存进了我的私有 GitHub 仓库。

我并不觉得人人都该去写软件。市面上好用的工具很多，花钱买省心，本就是极体面的事。

只是如果你也曾在某个寻常的下午，因为一个用着总差半寸的软件皱过眉，或者因为「我不是学这个出身的」而悄悄把一个好玩的念头按回抽屉——

或许下一次，不必急着把自己关回那只旧盒子里。

风已经在吹了，云层下面空得很。先试着把你想要的样子，一五一十说清楚。

说不定两三个小时之后，你也替自己盖好了一间合身的小房子。

---

<!-- lang: en -->

## Home-Cooked Software, and the End of Staying in Your Lane

Most modern utilities start out as quiet rooms and end up as airport lounges.

I had been using **Typeless** to think out loud at my desk. When ideas move faster than a keyboard, especially when you switch effortlessly between English and Mandarin mid-sentence, a good voice-to-structure tool feels indispensable. What slowly wore on me wasn't the core feature. It was everything crowding around it: the free word limit ticking down in the corner, the bright upgrade button, the referral banner, the affiliate pitch, even a hardware ad tucked beside my own words.

I didn't want a SaaS dashboard. I wanted a silent desk.

Earlier today, sitting with a long stretch of structured writing ahead of me, a practical question cut through the noise: I already build small web tools through vibe coding, so why am I still renting a voice workflow I can't control? What happens if I build my own native Mac app from scratch, with no word caps, no clutter, and every visual detail tuned to my own nervous system?

I assumed it would eat up the rest of the week.

It took less than three hours.

---

![A hand reaching out through a snowy opening into clear blue sky](/assets/images/posts/2026-12-15-building-labelle/sky-hand.jpg)

Whenever non-engineers hear stories like that, a very reasonable skepticism kicks in.

Online demos make AI coding look like vending-machine magic: type a prompt, collect a polished app. Anyone who has actually tried knows the real dread is getting stuck forty minutes in, staring at a cryptic macOS error with no idea whether you are one tweak away from a breakthrough or completely out of your depth.

So let me be honest about what those three hours actually looked like.

The first compiled app sat in my Applications folder and refused to open when I double-clicked it.

Once the window appeared, the microphone recorded thirty seconds of complete silence.

Once audio worked, macOS showed Accessibility switched on in bright blue while quietly blocking every background hotkey outside the app, because the operating system was still pinned to an earlier build's signature.

Then the cloud endpoint threw a 404. Then it replied in Traditional Chinese. Then it transcribed every hesitant filler word verbatim until we split transcription and editorial rewriting into a clean two-stage pipeline, and added an automatic retry vault so a server spike could never eat a long monologue again.

None of it was effortless. Every single fix happened through a very simple division of labor: I described the exact friction, took screenshots, and held the standard; the AI traced the logs, repaired the architecture, and rebuilt the binary.

I named the finished Mac app **LaBelle**, taking the second half of my own name. For the first time in my life, a piece of native desktop software lived on my machine solely because I had decided it should exist.

---

![Soft white clouds printed across woven blue fabric texture](/assets/images/posts/2026-12-15-building-labelle/fabric-clouds.jpg)

Getting software to compile turns out to be only half the story. Making something you actually want to live beside every day is a completely different discipline.

That is where a decade in fashion design stopped feeling like an unrelated past life and became the whole point.

The first UI draft looked like a printed editorial layout, handsome on paper and clumsy as a daily tool. We rebuilt it around quiet, native Apple frosted glass. When I asked to add a drop of signature Barbie pink to the recording indicator, pink bled into borders, sidebar icons, and focus rings until the whole window lost its composure. We stripped 99% of it back to monochrome obsidian and frosted glass, leaving pink strictly on the smallest living pulse.

Then I noticed the ticking timer on the floating recording pill: `0:25`, `0:26`, `0:27`.

I spoke two sentences and killed the timer immediately. A running clock puts subtle performance pressure on a speaker, like being timed during an oral exam. Good software should absorb friction, not project urgency back onto you.

We went through eight iterations on the tiny animation inside that floating capsule alone. The first wave looked clinical, like a hospital monitor. An early glowing orb jittered violently because of a phase-clock bug. A circular water-ripple version ended up looking comically anatomical before we redesigned it into a crisp, Bang & Olufsen-inspired acoustic ring. And once we placed four selectable styles side by side, three looked like soft neon fog while one looked like precision watchmaking. They didn't share a visual grammar.

So we unified all four under one restrained acoustic language: complete stillness when you pause to think, immediate physical response when you emphasize a word, and a capsule you can drag to any corner of your monitor where it stays remembered out of your line of sight.

---

What stayed with me long after closing the terminal wasn't just the satisfaction of shipping a neat personal tool. It was how suddenly an old career rule stopped making sense.

For most of our adult lives, we were quietly trained to stay in our lane.

Designers owned taste and visuals. Engineers owned systems and code. Business people owned revenue and strategy. Crossing lines made you look unfocused, or worse, like an amateur wandering onto someone else's floor.

Watching how fast AI has matured over the past year makes that old boundary feel almost obsolete.

We are entering a moment where **cross-disciplinary literacy compounds into genuine personal sovereignty**. When you already have a trained eye from design, and you take the time to understand how software systems actually fit together, how business loops close, and what makes a human being feel calm or hurried in front of a screen, your agency expands dramatically.

You stop being a passive tenant waiting for a product roadmap to match how you think. You stop mistaking your job title for the ceiling of what you can build. Knowing more across fields doesn't dilute your craft; it gives your craft room to breathe, experiment, and keep evolving into work that actually excites you.

---

![An oval pearl frame looking out at a solitary white sailboat on calm blue sea](/assets/images/posts/2026-12-15-building-labelle/pearl-frame.jpg)

I dictated the rough shape of this essay with LaBelle's main window closed. One tap of the right Option key, speaking at my own pace, watching clean prose land straight at the cursor while a tiny silver ring breathed quietly in the corner of my display.

Not everyone needs to build home-cooked software. Paying for thoughtful products made by great teams is still a bargain.

Still, if you have spent years inside one discipline, quietly curious about what sits past the edge of your title, this is a remarkably forgiving season to test that curiosity. You don't need to reinvent yourself overnight. Start with one small daily irritation you know intimately, describe clearly how it ought to feel, and see what happens when you refuse to settle for almost.

The lane was never as narrow as we were told.
