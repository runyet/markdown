# iOS 被拒 4.3a Cocos【2026全面解读】- 柏芝科技

<p><span style="color:#000000">​</span></p>

<h1>目前cocos依旧是众多语言中,遇到4.3a的概率最高的,而且是最难解决的</h1>

<h1><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/c072a635b122b0b87522a2bbb340ff2c.png" style="max-width: 100%; height: auto; display: block;"></h1>

<h1>&nbsp;</h1>

<h1>无数客户的自述:</h1>

<h2><br>
我的代码是新开发的 !</h2>

<h2>我的代码都是加密的!</h2>

<h2>我的客户端根本没有代码,我们都是热更新的!!!</h2>

<p>&nbsp;</p>

<p>请注意,所有的任何一个被拒案例 都是掌握苹果审核规律的重要依据</p>

<p>&nbsp;</p>

<p>我尝试对cocos开发的App的ipa 进行了拆解, 有了重大发现(其实早都发现了, 剧情需要)</p>

<p><img alt="" data-widget="image" height="256" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/6ea4faf781598cce5f954d821c7c3426.png" width="448"></p>

<p>我们发现cocos的代码最终其实被编译成jsc文件, 集成到ipa内部</p>

<p>&nbsp;</p>

<p>这个文件类似一个ts代码编译后的二进制文件, 我对这个jsc文件进行了多种尝试打开此文件, &nbsp;经过了九九八十一翻操作,&nbsp;我发现以我的水平很难打开此文件, 苹果可能不会破解这个文件, 也就是说苹果对你的ts代码一无所知</p>

<h1>&nbsp;</h1>

<h1>这是一件好事</h1>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>为什么这么说? &nbsp;</h1>

<p>&nbsp;</p>

<p>1: 苹果其实明确说明了: 出于对开发者知识产权的保护,不会逆向破解开发者源代码, 但是为了审核代码的相似度会提取重要特征</p>

<p>2: 根据大多客户的提审被拒案例来看, 无论是加密的代码, 新写的代码, 空代码都被苹果判断了4.3,说明这个jsc文件对苹果来说没有区分性,&nbsp;也就是说 不在审查范围</p>

<p>&nbsp;</p>

<h2><strong>这是一个非常重要的猜测, 让你在处理4.3的问题上直接大范围的排除疑点</strong></h2>

<p>&nbsp;</p>

<h1>那么4.3是什么导致的?&nbsp;</h1>

<p>&nbsp;</p>

<p>我通过研究cocos的项目结构 , 又发现了一个重大线索<br>
<br>
我发现cocos的结构设计并不干净, 尤其是cocos 2.x 版本, 自动构建的xcode项目结构如此混乱.但是最重要的还是 cocos2d引擎库, 是以静态库的方式集成的</p>

<p>&nbsp;</p>

<p><img alt="" data-widget="image" height="336" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/384a941f0cc93249281dfbfd1411845f.png" width="471"></p>

<p>这个cocos2d子工程其实是一个静态库工程, 在cocos3.x版本中不以子工程的这种形式出现在主工程中,但是仍然是静态库的形式存在, 只是存在的方式有所区别, 最终的编译产物都是相同的, 那么了解静态库的开发者可能知道, 静态库最终被编译到可执行文件中.<br>
<br>
<br>
<img alt="" data-widget="image" height="305" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/ce7255a1baeecfd783a282f8d5180ad7.png" width="395"></p>

<p>&nbsp;</p>

<p>这也是cocos的项目 , 可执行文件偏大的最重要的原因, 上图是一个空工程, 可执行文件高达12.4M,里面应该大部分由cocos2d静态库构成</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>你是否知道了cocos为什么4.3a概率这么高的原因? 就是引擎.<br>
<br>
&nbsp;</h1>

<p>那么你可能会有很多疑问:</p>

<p><br>
1: 不可能!&nbsp; &nbsp;cocos引擎上架的太多了, 不可能是引擎问题, 不然都不会上架</p>

<p>2: 我们之前一直上架都没问题, 就是最近上架被拒4.3a很多</p>

<p>3: 我们有很多马甲包 上架的有很多, 只有个别4.3a, 这个怎么解释&nbsp;</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>我可以直接告诉你 , 引擎虽然是导致代码重复的主要原因, 但并不是所有APP因为代码重复都会被拒4.3a ,苹果明确表明 , 会结合代码 , 类型 功能, 体验质量 . 综合判定4.3a, 而不是单单某一个问题</p>

<p>&nbsp;</p>

<p>比如你的cocos 的App 是一个棋牌类型,&nbsp; 那么其他人使用和你同样的cocos引擎,&nbsp; 但APP类型是教育类, 你们不会因为引擎重复判定4.3a,&nbsp; 那么比如你的棋牌类型和其他人的棋牌都是由cocos引擎构建, 功能, 玩法几乎雷同, 那么你很有可能被打回4.3a.&nbsp;</p>

<p>&nbsp;</p>

<p>下面我们看一组普通的cocos APP的查重结果</p>

<p><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/43bf310d8ed220032c26bf6f86c138fe.png" style="max-width: 100%; height: auto; display: block;"><br>
&nbsp;</p>

<p>重复非常的多.&nbsp;</p>

<p>&nbsp;</p>

<h1>那么问题来了,如何处理引擎</h1>

<p><img alt="" data-widget="image" height="261" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/98369cbf99def5e4474ab15bae9b54d2.png" width="586"></p>

<p>通过查看cocos2d 的静态库工程源码发现, 这个工层其实是由c++编写, 而且代码量非常大.</p>

<p>&nbsp;</p>

<h1>目前我们列举几个处理方式:</h1>

<p>1: 修改源代码 , &nbsp;(pass, 修改源码之后cocos端调用会出现混乱)</p>

<p>2: 将静态库包装成动态库, 从可执行文件中抽离 (pass, 我亲自尝试将cocos2d静态库,抽离成pod形式集成,但是有大量报错, 搞的我头昏脑涨)</p>

<p>3: 编译过程中将cocos2d符号混淆&nbsp;(pass, 和修改源代码同理,&nbsp; 符号的混淆会引起c++和&nbsp; js调用混乱)</p>

<p>4: 重写引擎(可取✅)</p>

<p>5: 加固引擎(可取✅)</p>

<p>当然方案4和方案5 实现起来并不简单</p>

<h1>&nbsp;</h1>

<h1>重构引擎</h1>

<p>cocos引擎几乎可以分为两种一种是 cocos2 ,&nbsp; 一种是cocos3 .&nbsp;&nbsp;</p>

<p>我们来看一个cocos2的重构引擎的代码扫库重复情况</p>

<p><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/1005c96c955f947562a5b188112d749d.png" style="max-width: 100%; height: auto; display: block;"></p>

<p>代码重复降低到一万级别,我们在看来重构后的引擎二进制大小</p>

<p><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/f9fbf3f9430e9a1b82f66da78309513c.png" style="max-width: 100%; height: auto; display: block;"></p>

<p>我们发现 cocos2的引擎 由默认的14M 降低到了6M, 那么你也许会知道, 越少的代码就会代码越少的重复</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>我们来看一个cocos3的重构引擎的代码扫库重复情况</p>

<p><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/c52f77e215fc636b57973f64e7f834d0.png" style="max-width: 100%; height: auto; display: block;">代码重复降低到两三万级别,&nbsp; 比重构后的cocos引擎明显大不少, 这是合理的,&nbsp; 因为官方的cocos3引擎也是比cocos2 略大,我们再来看看二进制大小</p>

<p><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/21aba62d77b27ab762e4d052a74bb534.png" style="max-width: 100%; height: auto; display: block;"></p>

<p>&nbsp;</p>

<p>从系统引擎默认的25M, 降低到了14M.&nbsp;</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h3>那么以上两个重构引擎 已经过审,&nbsp; 得到了最真实的验证, 但是重构的引擎过程是非常复杂的, 重构的引擎可能还会根据每个app的模块不同 来编译不同的引擎,&nbsp; &nbsp;那么这依然不是最佳方案, 最佳的方案就是</h3>

<h1><br>
<br>
二进加固</h1>

<p>这里的二进制加固是一种行业内传统的叫法,&nbsp; 本身并不是加防,或者防破解的意思,&nbsp; 我们统称把直接修改ipa的二进制加做加固</p>

<p>&nbsp;</p>

<p>部分开发者其实对加固并不陌生,&nbsp; 市面上也有很多加固工具, 比如什么ipaguard, 易盾, 顶象等等产品, 但是他们的核心工作原理基本一致, 就是替换二进制中的符号&nbsp;</p>

<p>&nbsp;</p>

<p>说白了就是从二进制全量扫描开发者符号&nbsp; 统一无脑进行映射, 我可以直接告诉你以上这些产品都是过时的垃圾, 不要去使用,&nbsp; 要么就是无效果, 要么就是加固后各种闪退,&nbsp; 因为符号的无脑映射 必然会误伤一些同名符号,&nbsp; 想要真正的弄清楚加固, 比如了解二进制的构成,&nbsp; 编译过程,&nbsp; 存储原理, 当然开发者了解这些实在是脱离本身的开发的本职工作</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>我说一下我的加固工具, 准确来说叫做二进制密封</h1>

<p>&nbsp;</p>

<p>当然这个工具耗费了无数个日夜, 几乎是一款革命性的产品, 我把我研发的这款加固工具 称之为&nbsp; "核武器".</p>

<p>&nbsp;</p>

<p>我的加固原理并不是传统的符号映射,&nbsp; 因为只要存在映射, 就会误伤, 我废弃了早期的映射方案,&nbsp; 而是改成二进制密封</p>

<p>&nbsp;</p>

<p>我们来看一个二进制的基本组成<br>
<img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/dba4bdc9fda3f9787a692e531db978dc.png" style="max-width: 100%; height: auto; display: block;"></p>

<p>你会发现 二进制几乎是由几个大段组成, 每个段里面会有一些节 组成<br>
<br>
比如 text段 由 text节,__const节,&nbsp;__objc_methname,__cstring 组成, 当然每个节的存储的信息不同,&nbsp; 作用也不同, 比如</p>

<p>text节是一个执行节, 里面全是机器码 ,对应的就是你的源码中的方法体的机器码, 记住是方法体, 就是方法的实现, 不包含方法名</p>

<p>&nbsp;</p>

<p>那么方法名,类名放在哪里? 没错就是__objc_methname,&nbsp;__objc_classname, 如果是swift开发的还会有一些swift相关的节,比如<img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/1595a53e3ab25e507419f742c86ec0ca.png" style="max-width: 100%; height: auto; display: block;"></p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>那么你是否有一些基础的认识了,&nbsp; 二进制的运行原理不过是节和节的相互访问, 通过指针的形式.&nbsp; &nbsp;开发者符号存在符号节,&nbsp; 开发者方法实现 存在机器码,&nbsp; 他们之前来通过指针访问 并实现了 二进制运行</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>那么你是否会有一个思路?</h1>

<h3><br>
<br>
既然替换符号方案问题太多, 我们是否能把各种节加密, 然后在运行的时候解密呢?&nbsp;</h3>

<h3>只要解密成功, 一切不都恢复了吗,&nbsp; 这样不会有替换符号误伤的缺陷</h3>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>我可以直接告诉你 : 不能,&nbsp; &nbsp;接下来你对了解到一个新的词汇&nbsp;<br>
<br>
w^x&nbsp;<strong>写入与执行互斥</strong>,&nbsp; &nbsp;可运行节不可修改,&nbsp; 可修改节不能运行,&nbsp; 这一个限制就把你的加解密方案pass了</p>

<p>&nbsp;</p>

<p><a href="https://www.appstore.love/">遇到4.3a就找柏芝科技或者微信xsooop</a></p>

<p>&nbsp;</p>

<p>注:引用此文章者必须标识来源于柏芝科技,否则后果自负</p>
