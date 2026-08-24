(144) 7 INSANE loops you need to try right now - YouTube
https://www.youtube.com/watch?v=F4a8aMLb678

Transcript:
(00:00) Loops are emerging as the single biggest unlock for people building software with artificial intelligence right now. But most people don't even know what loops are. And so today, I'm going to tell you what loops are. I'm going to show you why they're valuable. And then I'm actually going to give you many specific use cases that you can use loops for today.

(00:00)【中文】目前，循环（Loops）正在成为使用人工智能构建软件的人们的最大解锁点。但大多数人甚至不知道循环是什么。因此今天，我要告诉你什么是循环。我要向你展示它们为什么有价值。然后我还会给你许多具体的用例，让你今天就能开始使用循环。

(00:24) So what is a loop? A loop is a way to allow your AI coding agent to work autonomously towards a specified goal. The most important thing about loops is that it removes humans that allows the agent to work much more quickly towards this defined goal. And if it sounds very theoretical, I am going to break it down. So what is a loop more specifically? Well, you need two things.

(00:24)【中文】那么什么是循环？循环是一种让你的 AI 编码代理能够朝着指定目标自主工作的方式。循环最重要的特点是它移除了人类，这让代理能够更快地朝着这个既定目标工作。如果这听起来太理论化了，我来拆解一下。那么循环更具体是什么？你需要两样东西。

(00:51) You need a trigger and you need a goal. With those two things, you can complete the loop. A trigger is what kicks off the loop. And there are three ways to kick off a loop. One, you can do so manually. You literally tell the agent, go do this loop. Two is schedule. You can schedule a loop to happen at a certain time of day or on a repeating schedule.

(00:51)【中文】你需要一个触发器和一个目标。有了这两样东西，你就完成了循环。触发器是启动循环的东西。有三种方式可以启动循环。第一，你可以手动启动。你直接告诉代理，去执行这个循环。第二是定时。你可以安排循环在一天中的某个特定时间或在重复的计划上发生。

(01:15) And then three, you have actions. You can have the loop kick off based on some kind of action like opening a PR. Now to fully remove the human, we wouldn't want to kick everything off manually, but sometimes it is required. All right? And for the goal, the goal can be basically one of two things. It can be verifiable or we can use LLM as a judge.

(01:15)【中文】然后第三是动作。你可以让循环基于某种动作（比如打开一个 PR）来启动。为了完全移除人类，我们不想一切都手动启动，但有时这是必要的。对吧？至于目标，目标基本上可以是两种之一。它可以是可验证的，或者我们可以使用 LLM 作为评判者。

(01:37) So if it's verifiable, it is something concrete, some specific number or some way to test it deterministically. If it is LLM as a judge, that means we're giving the model the ability to determine when it has reached the goal. Let me give you two examples. So for verifiable 100% test coverage in our codebase as an example, that is something that we know for sure and we have a nice way to test against when it is true.

(01:37)【中文】如果是可验证的，那就是一些具体的东西，某个特定的数字或某种确定性的测试方式。如果是 LLM 作为评判者，那就意味着我们赋予模型决定何时已经达到目标的能力。让我给你两个例子。对于可验证的目标，以代码库中 100% 的测试覆盖率为例，这是我们确定的，而且我们有一个很好的方式来测试它何时为真。

(02:07) And for LLM as a judge, one example would be refactor until satisfied. And the satisfaction just means you as the LLM get to determine when we are satisfactorily refactored enough. All right, enough of the theoretical. Let me actually show you some examples. So, a lot of people talk about loops, but they don't actually give concrete use cases.

(02:07)【中文】至于 LLM 作为评判者，一个例子是"重构直到满意"。而满意的意思就是你作为 LLM，由你来决定何时已经满意地重构好了。好了，理论就讲到这里。让我实际给你展示一些例子。很多人都在谈论循环，但他们实际上并没有给出具体的用例。

(02:29) And I wanted to fix this. That is why I am launching the loop library. It is a free library. I'm basically taking all the loops that I use and the ones that I see other people use and putting them in a single place so you can see them. You can be inspired by them to create your own loops or you can simply copy them straight from here. It's free.

(02:29)【中文】而我想改变这一点。这就是为什么我要推出循环库（loop library）。这是一个免费的库。我基本上是把所有我自己使用的循环，以及我看到其他人使用的循环，放在一个地方，这样你就可以看到它们。你可以从中获得灵感来创建你自己的循环，或者你可以直接从这里复制它们。完全免费。

(02:49) I'm going to drop the link down below. So, let's go over it. This is definitely my favorite loop and it's going to show you exactly how loops work. This is the sub50ms page load loop. Let me click into it. And here we are. So the objective of this loop is to get every single page load in my app under 50 milliseconds. And so that is the goal.

(02:49)【中文】我会在下方放上链接。那么，我们来看看。这绝对是我最喜欢的循环，它将向你准确展示循环是如何工作的。这就是"亚50毫秒页面加载循环"。让我点进去。就在这里。这个循环的目标是让我应用中每一个页面加载都在 50 毫秒以内。这就是目标。

(03:14) It is a very concrete well-defined goal which really makes building a loop easier. So what I tell it is continue optimizing the code for speed. After each significant change, measure page load performance across every page under the same repeatable test conditions. continue until that's the loop continue until every page loads in under 50 milliseconds.

(03:14)【中文】这是一个非常具体且明确的目标，这使得构建循环更加容易。我告诉它的是：持续优化代码的速度。在每次重大改动后，在相同的可重复测试条件下测量每个页面的加载性能。继续——这就是循环——继续，直到每个页面的加载都在 50 毫秒以内。

(03:41) So it is literally going to go through my entire application, every window, every page, every modal, load it. If it's above 50 milliseconds, it's going to continuously optimize it until it gets it under 50 milliseconds. Once it's done with one, it moves on to the next. That's the loop. That's the goal.

(03:41)【中文】所以它实际上会遍历我的整个应用程序，每一个窗口、每一个页面、每一个模态框，加载它。如果超过 50 毫秒，它就会持续优化，直到将其降到 50 毫秒以内。完成一个后，就转到下一个。这就是循环，这就是目标。

(04:02) But how do I actually do that? How do I actually kick it off? Well, the trigger in this case is me. I am the human and I'm going to manually kick off this loop. You can certainly set it on a schedule and you can even trigger it on, let's say, a PR open. So, every time you open a new PR, you also want to make sure that that new PR doesn't make the page load over 50 milliseconds.

(04:02)【中文】但我实际上该怎么做呢？我实际上如何启动它？在这种情况下，触发器就是我自己。我就是那个人，我要手动启动这个循环。你当然可以设置定时计划，甚至可以在比如打开 PR 时触发它。这样，每次你打开一个新的 PR，你也想确保那个新 PR 不会让页面加载超过 50 毫秒。

(04:25) So, let's kick it off. So, we're going to click copy right here. All you have to do is paste it in. So I have the prompt right there. And then at the end or at the beginning, it doesn't matter. Type slashgoal. And this is a feature in codeex. Claude code also has a /goal feature. But as soon as you have this slashgoal, it's telling codeex to continue working until the condition is met.

(04:25)【中文】那么，让我们启动它。我们在这里点击复制。你所要做的就是粘贴进去。我这里就有了提示词。然后在末尾或开头，无所谓顺序。输入 slash goal（/goal）。这是 codeex 的一个功能。Claude Code 也有 /goal 功能。一旦你设置了 slash goal，就是告诉 codeex 持续工作直到条件被满足。

(04:49) The condition of every page loads under 50 milliseconds. That's it. You just hit go. And it might run for 10 minutes. It might run for 10 hours. it will just continue to run until it meets the goal. And so you do have to keep a close eye on it if you're under a token budget constraint. So here it is in action. I sent this as a goal.

(04:49)【中文】条件就是每个页面在 50 毫秒以内加载完成。就是这样。你只需要点开始。它可能运行 10 分钟，也可能运行 10 小时。它会持续运行直到达到目标。所以如果你的 token 预算有限，确实需要密切关注它。接下来看看它的实际运行。我把这个作为目标发送了出去。

(05:08) Look for more optimizations to make sure every page loads in under 50 milliseconds on production. It worked for nearly 50 minutes. So I'm treating this as a production performance goal. I'll first measure the real team's page request path. And it basically, as you can see here, went through every single page and optimized it to load under 50 milliseconds.

(05:08)【中文】寻找更多优化方案，确保每个页面在生产环境中都在 50 毫秒以内加载。它工作了将近 50 分钟。所以我把这当作生产环境的性能目标。我会先测量真实团队的页面请求路径。如你所见，它基本上遍历了每一个页面，并将其优化到 50 毫秒以内加载。

(05:30) Loops are the frontier of AI workloads. And if you want to power them reliably and at production scale, use the sponsor of today's video, Digital Ocean. If you're running production inference, you're probably running into some of these problems. Your inference stack is too complex to operate. costs are unpredictable and I'm spending more time managing the infrastructure than actually building the things to be on the infrastructure.

(05:30)【中文】循环是 AI 工作负载的前沿。如果你想可靠地、以生产规模来驱动它们，请使用本期视频的赞助商——Digital Ocean。如果你正在运行生产推理，你可能会遇到以下一些问题。你的推理堆栈太复杂难以运维。成本不可预测，我花在管理基础设施上的时间比实际构建基于该基础设施的产品的时间还多。

(05:53) And most teams find out the hard way that the hard part of building AI applications is not using the model. It's actually everything around the model. The operational overhead, the fine-tuning inference complexity, the costs that become harder to predict as you scale. And that's why I want to tell you about Digital Ocean, the partner of this video.

(05:53)【中文】大多数团队在艰难的实践中发现，构建 AI 应用的难点不在于使用模型本身，而是模型周围的一切。运维开销、微调推理的复杂性、随着规模扩大变得越来越难以预测的成本。这就是为什么我想向你介绍本期视频的合作伙伴 Digital Ocean。

(06:15) Digital Ocean is designed to minimize the total cost of ownership by giving teams a simpler path to production AI. They provide infrastructure that is optimized for inference and a vertically integrated core cloud that provides efficiency at scale. Vertically integrated is the key word. And with transparent usage based pricing that makes costs easy to predict.

(06:15)【中文】Digital Ocean 旨在通过为团队提供一条更简单的通往生产 AI 的道路来最小化总拥有成本。他们提供针对推理优化的基础设施和在大规模场景下提供效率的垂直整合核心云。垂直整合是关键词。加上透明的基于使用量的定价，使成本易于预测。

(06:38) So, if you want to spend less time managing your infrastructure and actually building the thing you're excited about, Digital Ocean is the way to go. So, go check it out. They've been a fantastic partner. I've actually been using Digital Ocean for well over a decade at previous companies, so I can vouch for them. Go check them out.

(06:38)【中文】所以，如果你想在管理基础设施上花更少的时间，而将更多时间用于实际构建你兴奋的产品，Digital Ocean 就是不二之选。所以去看看吧。他们一直是非常棒的合作伙伴。实际上我在之前的公司已经使用 Digital Ocean 超过十年了，所以我可以为他们背书。去看看吧。

(06:53) Link down below. Now, back to the video. Here's another loop that I really like. This is called the overnight docs sweep. Each night, review the codebase in full and make sure all documentation reflects the latest changes from the previous day. update the documentation as needed, then open a poll request with those changes.

(06:53)【中文】链接在下方。现在回到视频。这是另一个我非常喜欢的循环。它叫做"隔夜文档扫描"（overnight docs sweep）。每天晚上，全面审查代码库，确保所有文档都反映了前一天的最新变更。根据需要更新文档，然后打开一个 PR 提交这些更改。

(07:11) So, what I am doing is I'm making sure we have complete documentation based on any changes we may have made. This is an example of LLM as a judge. There's no verifiable way to know if we have complete documentation coverage. There may be some ways that we can say, okay, as long as a piece of documentation covers this section of the code, but ultimately what we're doing is saying, okay, LLM, you decide.

(07:11)【中文】所以我要做的是确保基于我们可能做出的任何变更，拥有完整的文档。这是 LLM 作为评判者的一个例子。没有可验证的方式来知道我们是否拥有完整的文档覆盖。也许有一些方式可以说，好的，只要某段文档覆盖了代码的这一部分就行，但最终我们所做的是说：好的，LLM，你来决定。

(07:36) So, how do we actually use this? Well, once again, just hit the copy button. We're going to come into codeex. We're going to click this automations tab. We're going to create via chat. We're going to delete this portion. I don't know why they put that in there, but I want to set up an automation. Then, we paste in what we just copied, and then each night review the codebase in full.

(07:36)【中文】那么，我们实际上如何使用它呢？同样地，只需点击复制按钮。我们进入 codeex。点击 automations（自动化）标签页。通过聊天创建。删除这一部分。我不知道为什么他们放了那些内容进去，但我要设置一个自动化。然后，我们粘贴刚才复制的内容，即每天晚上全面审查代码库。

(07:54) hit go and let it run and hopefully it will set up an automation just like this. So there we go. I'll set this up as a recurring automation. So first I'm loading the automation tool rather than writing a one-off note. Perfect. So this is a way to keep your documentation always up to date. It is awesome.

(07:54)【中文】点击开始，让它运行，希望它会像这样设置一个自动化。好了。我会把这个设置为一个定期运行的自动化。首先我加载的是自动化工具，而不是写一个一次性的笔记。完美。这是一种让你的文档始终保持最新的方式，非常棒。

(08:11) And by the way, I created this website with here.now. So shout out to here.now the partner on the loop library. I created it and I simply said deploy to here. Now and it was done. It's so easy. Next is the architecture satisfaction loop. This is one that Peter Steinberger himself says he uses often. Here we go. Refactor until you are happy with the architecture.

(08:11)【中文】顺便说一下，我用 here.now 创建了这个网站。所以特别感谢 here.now，循环库的合作伙伴。我创建了它，然后简单地说了一句"部署到 here.now"就完成了。太简单了。接下来是"架构满意度循环"。这是 Peter Steinberger 本人说他经常使用的一个。开始吧。重构，直到你对架构满意为止。

(08:38) Here is the trigger and the goal all in one sentence. Refactor, which is what the loop is going to do, until you are happy with the architecture. Happy with the architecture is the goal. This is another example of LLM as a judge. We can even give it more guidance on what happy with the architecture means. We can say be very strict about simplicity or make sure every single line of code is dry.

(08:38)【中文】这里的触发器和目标全在一句话中。重构——这是循环要做的事情——直到你对架构满意。"对架构满意"就是目标。这是 LLM 作为评判者的另一个例子。我们甚至可以给它更多关于"对架构满意"含义的指导。我们可以说"对简洁性非常严格"或者"确保每一行代码都是 DRY 的"。

(09:03) Then after each significant step, live test the system, run auto review and commit. Track progress in and then we give it a markdown file to track the progress. This is fantastic. So it's tracking its loop as it's actually looping. Now you can kick this off manually or you can run it every night. So let's say during the day you're deploying a bunch of code and then every night you're just making sure that it's refactored, it's dry, and it looks really solid.

(09:03)【中文】然后在每个重大步骤之后，实时测试系统，运行自动审查并提交。跟踪进度——然后我们给它一个 markdown 文件来跟踪进度。这太棒了。所以它在实际循环过程中不断跟踪自己的循环。你可以手动启动它，也可以每天晚上运行它。比如说白天你部署了一堆代码，然后每天晚上就确保它被重构了、是 DRY 的，看起来非常坚实。

(09:30) So very good way to keep your codebase very clean. Next, another one of my favorites, the logging coverage loop. So let's click into it. Basically, what this loop is going to do is make sure that we have thorough logging throughout our app. And there's another loop that builds off of this that I'm going to show you in a minute, which these two loops together, you can start to see how loops can become so powerful.

(09:30)【中文】所以这是保持代码库非常干净的好方法。接下来，另一个我最喜欢的——"日志覆盖循环"。让我们点进去。基本上，这个循环要做的是确保我们的应用中有详尽的日志。还有一个基于此之上的循环，我稍后会给你展示。这两个循环组合在一起，你就能开始看出循环可以变得多么强大。

(09:53) So, this says, "Review the systems logging and add missing coverage until every important path produces useful tested logs." And again, this just makes sure that we have logging for everything. And this is going to be manually kicked off. And this is going to be LLM as a judge because it says every important path and important is non-deterministic.

(09:53)【中文】这里写道："审查系统日志并补充缺失的覆盖，直到每条重要的路径都能产生有用的、经过测试的日志。"同样，这只是确保我们对所有内容都有日志。这将是手动启动的。这将是 LLM 作为评判者，因为它说的是"每条重要的路径"，而"重要"是非确定性的。

(10:17) It just means the LLM gets to decide what's important and what isn't. And by the way, if you want hands-on help with loops and other AI topics at your company, my team is offering free consulting sessions. I'm going to drop a link down below. We're only doing a few of these, so go apply if you're interested. Would love to talk to you. All right, so now imagine this.

(10:17)【中文】这意味着由 LLM 来决定什么是重要的、什么不是。顺便说一下，如果你想在你的公司获得关于循环和其他 AI 主题的实操帮助，我的团队正在提供免费的咨询会。我会在下方放上链接。我们只做几场这样的咨询，所以如果你感兴趣就去申请吧。很乐意和你聊聊。好了，现在想象一下这个场景。

(10:35) You have full logging coverage, but what do you actually do with those logs? Well, I have another loop for you. This is called the production error sweep. Every single night, we're going to review our production logs for errors. If you find an actionable issue, trace it to its root cause, fix it, verify the fix, and open a pull request.

(10:35)【中文】你有了完整的日志覆盖，但你实际上拿这些日志做什么呢？我还有另一个循环给你。这叫做"生产错误扫描"（production error sweep）。每天晚上，我们要审查生产日志中的错误。如果你发现了一个可处理的问题，追溯到它的根本原因，修复它，验证修复，然后打开一个 PR。

(10:57) Then, ping me in Slack with the findings and PR link. If no actionable errors are present, ping me with that result instead. So we are kicking off a loop every night and the loop is looking for every error in the logs and we'll fix them one by one with the end goal being no more unressed errors in the logs. So that is a very concrete goal for this loop. All right, here's another loop.

(10:57)【中文】然后，在 Slack 中通知我结果和 PR 链接。如果没有可处理的错误，就通知我这个结果。所以我们每天晚上都在启动一个循环，循环会查找日志中的每一个错误，并逐一修复它们，最终目标是日志中不再有未解决的错误。所以这是一个非常具体的目标。好了，这是另一个循环。

(11:22) Something incredibly important to any website owner, any app owner is SEO. And not only SEO, now GEO. So, here's the SEO GEO visibility loop. Run an SEO GEO audit across crawlability, indexation, page intent, titles, internal links, structured data, source citations, and answer first content. Rank the gaps.

(11:22)【中文】对于任何网站所有者、任何应用所有者来说极其重要的一件事就是 SEO。而且不仅是 SEO，现在还有 GEO。所以这里是"SEO GEO 可见性循环"。在可爬取性、索引化、页面意图、标题、内部链接、结构化数据、来源引用和答案优先内容方面运行 SEO/GEO 审计。对差距进行排名。

(11:46) I'm not going to read the whole thing. Fix the highest leverage issues. Rerun the same crawl. And here's the loop. Repeat until no critical technical issues remain. Again, you might have one issue. you might have 50 issues. The point is we've now kicked off a loop that fixes all of them until no more issues are present.

(11:46)【中文】我不会全部读完。修复最高杠杆的问题。重新运行相同的爬取。循环就在这里。重复，直到没有关键的技术问题残留。你可能有 1 个问题，也可能有 50 个问题。关键是，我们现在启动了一个循环来修复所有这些问题，直到没有任何问题为止。

(12:10) So, this is a really cool one to run, let's say, once a week. All right, here's one of my favorite and one of the most handwavy loops that I have, but listen to this. This is called the full product evaluation loop. Create n realistic scenarios covering every major capability. Before testing, define clear success criteria and choose a consistent evaluation method such as past fail checks or a scoring rubric.

(12:10)【中文】所以这个循环很适合比如说每周运行一次。好了，这是我最喜欢的也是我手上最模糊的循环之一，但听听这个。这叫做"完整产品评估循环"。创建 n 个覆盖每个主要功能的现实场景。在测试之前，定义明确的成功标准，并选择一致的评估方法，比如通过/失败检查或评分量表。

(12:32) Run every scenario under the same conditions and record evidence for each outcome. Fix the underlying cause of anything that that does not meet the criteria. Rerun the affected scenarios and then rerun the complete test. Continue until every scenario meets the original quality bar. Now, a lot of you might be thinking, "Wow, that just sounds like tests, right? It's just like a test suite.

(12:32)【中文】在相同条件下运行每个场景，并记录每个结果的证据。修复任何不符合标准的根本原因。重新运行受影响的场景，然后重新运行完整的测试。继续，直到每个场景都达到原始的质量标准。你们很多人可能会想："哇，这听起来就像是测试，对吧？就像一个测试套件。"

(12:54) Well, kind of. But this is actually non-deterministic. This is allowing the model to go through every single use case in your application, in your product, figure out if it's good enough, determined by the LLM, and update it if necessary. This one really does work. It takes like 12 hours at times or more, but it really does come up with very good optimizations.

(12:54)【中文】嗯，差不多。但这实际上是非确定性的。这是允许模型遍历你应用、你产品中的每一个用例，判断是否足够好（由 LLM 判断），并在必要时进行更新。这个确实有效。有时需要 12 小时甚至更多，但它确实能提出非常好的优化方案。

(13:20) Now, you can also customize this for your specific app. So, for example, I'm building something right now that requires me asking a question of an LLM and it providing a really accurate response with sources. So, I tell it, come up with 100 different use cases, wide ranging use cases for asking the LLM questions and judge whether the response is good enough.

(13:20)【中文】当然，你也可以针对你的特定应用进行定制。比如，我现在正在构建的东西需要我向 LLM 提问，然后它提供一个非常准确的、带来源的回复。所以，我告诉它，想出 100 个不同的用例，各种广泛的用例来向 LLM 提问，并判断回复是否足够好。

(13:44) If it's not, iterate and improve it. So, I could keep going, but if you want to find all of the loops and any new ones that I discover, go check out the loop library. I'm going to drop a link down below. And once again, shout out to here. Now for hosting the loop library. Okay, so there are two major caveats with loops that I have to tell you about.

(13:44)【中文】如果不够好，就迭代改进。好了，我可以继续讲下去，但如果你想找到所有的循环以及我发现的任何新循环，去看看循环库吧。我会在下方放上链接。再次感谢 here.now 托管循环库。好了，关于循环有两个重要的注意事项我必须告诉你。

(14:04) Number one is it's not for every problem yet. Designing a loop isn't always easy. Specifically, coming up with the goal for the loop is not easy. If something can be verified like every page loads under 50 seconds, that is perfect for a loop. When we have to have the AI judge, LLM is a judge whether a goal is met or not. That's when it becomes a little more brittle because we are leaving taste and judgment up to the model.

(14:04)【中文】第一，它目前还不适用于每一个问题。设计一个循环并不总是容易的。具体来说，为循环提出目标并不容易。如果某些事情可以被验证，比如每个页面在 50 毫秒以内加载，那对循环来说就是完美的。当我们必须让 AI 来判断（LLM 作为评判者）目标是否达成时，就会变得有点脆弱，因为我们把品味和判断力交给了模型。

(14:35) This becomes even more difficult when we're talking about building features. I have not really found a way to build features with loops. You cannot say loop until we build a full permissioning system. I mean, you technically can, but I'm not doing it because I don't know which direction the AI is going to go. I don't know what features it's going to build.

(14:35)【中文】当我们谈到构建功能时，这就变得更加困难了。我还没有真正找到一种用循环来构建功能的方法。你不能说"循环直到我们构建出一个完整的权限系统"。我的意思是，技术上你可以这样做，但我不会这么做，因为我不知道 AI 会朝哪个方向走。我不知道它会构建什么功能。

(14:56) I don't know when or how it's going to decide which features are worthwhile versus which are not. So, that makes it not great from day zero feature building. Now, one example of building a product from scratch using a loop is something I did where I told the model as a goal to clone Excel feature parody and it was running for days and days and days until I finally stopped it.

(14:56)【中文】我不知道它何时或如何决定哪些功能值得做、哪些不值得。所以这让循环不太适合从零开始的功能构建。不过，从零开始构建产品使用循环的一个例子是我曾经做的——我把"克隆 Excel 的功能对等"作为目标告诉模型，然后它运行了好多天好多天，直到我终于停下来。

(15:25) It actually opened up Excel on my computer, used computer use, and literally clicked through and made sure that it had feature par. And yes, it was running for days before I finally stopped it. So, I do not recommend doing that. And that brings me to the second big caveat. Loops are very expensive. They are churning through tokens autonomously until they hit the goal.

(15:25)【中文】它实际上在我的电脑上打开了 Excel，使用了电脑操控功能，真的是逐一点击确认，确保它达到了功能对等。是的，它运行了好几天我才最终停下来。所以我不建议你这样做。这就引出了第二个重要的注意事项。循环非常昂贵。它们在自主地消耗 token 直到达到目标。

(15:49) Some of these agents might run for 10 minutes. Some of them can run for days. So, for you token maxers out there, loops are fantastic. But for those of you who don't have an unlimited token budget, this might not work for you today. And by the way, if you like coding with loops, you might also like these four open- source projects that I reviewed that you can use right

(15:49)【中文】其中一些代理可能运行 10 分钟，有些可以运行好几天。所以对于你们这些 token 大户来说，循环非常棒。但对于那些没有无限 token 预算的人来说，目前这可能不适合你。顺便说一下，如果你喜欢用循环来编程，你可能也会喜欢我评测过的这四个你现在就可以使用的开源项目——
