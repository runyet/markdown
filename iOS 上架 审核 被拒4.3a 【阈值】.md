# iOS 上架 审核 被拒4.3a 【阈值】

<p>&nbsp;</p>

<p>我们这边文章内容较深,初学的开发者可能无法理解. 希望可以攒点收藏关注, 以便于巩固</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>在一个ipa包中, 我们可以通过拆解发现 有以下部分组成<br>
<br>
1: 可执行文件<br>
2: 动态库</p>

<p>3: 资源文件</p>

<p><img alt="" data-widget="image" height="417" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/af4466bdf43453d99a8d7f3ae85b112e.png" width="508"></p>

<p>那么苹果审核也是基于这几个作为主要查重指标进行4.3的判断</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>可执行文件</h1>

<p>可执行文件其实是一个二进制文件,里面是由机器码组成, 通过层层反编译 我们才能得到高级代码, 也就是我们开发的oc,swift,go 等源代码</p>

<p><img alt="" data-widget="image" height="415" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/bba16e0088dee4a6dd3394289670040b.png" width="459"></p>

<p>&nbsp;</p>

<h1>动态库</h1>

<p>你适用的一些三方插件,比如AFN ,SD, MJ, 等等三方库插件目前大部分都是以动态库的形式存在ipa包的framework文件夹中,而不是编译到可执行文件中, 当然不是所有的插件都是动态库的形式存在,少部分以静态库的形式存在</p>

<p><img alt="" data-widget="image" height="293" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/049b0b7f701ee18804e2457ac2dab48d.png" width="593"></p>

<p>我们看到动态库也是一个执行文件, 不错, 其实他们都属于二进制文件, 本身没有太大的差距.里面同样是机器码, 通过层层反编译得到高级代码</p>

<p>&nbsp;</p>

<p><img alt="" data-widget="image" height="479" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/f99f19786847a2deb004f205b2cf5506.png" width="561"></p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>资源文件</h1>

<p>&nbsp;</p>

<p>资源文件就比较简单了,其实就是ipa里面的, png, gif,mp4,mp4,json,bundle,ttf, 等等我们统称为资源文件</p>

<p><img alt="" data-widget="image" height="230" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/a1aced4d20cf84b27c6f27ffe99b1635.png" width="646"></p>

<p>&nbsp;</p>

<h1>重点来了&nbsp;</h1>

<p>我们在简单的介绍了ipa的组成后, 来进行苹果的机审预测和分析</p>

<h3><br>
苹果在对比的时候采用是什么方式?&nbsp;</h3>

<p>&nbsp;</p>

<h1>阈值</h1>

<h1>&nbsp;</h1>

<p>对没错,就是阈值设计,&nbsp; 什么含义?</p>

<p>&nbsp;</p>

<p>在最近的苹果机审中,我会发现一个之前分析错误的猜想,&nbsp; 我之前以为苹果采用的是相似度设计, 比如你的ipa进入苹果的数据库开始扫描, 列出固定几个相似度最高的,&nbsp; 按相似度数据排列.人工逐个对比</p>

<p>&nbsp;</p>

<p>但是我发现并不是这样, 自从我发现苹果的机审&nbsp; 会锁定一个app,&nbsp; 有的时候会锁定几百个app, 这个真实的线索来看,&nbsp; 我确定苹果采用的是阈值设计,&nbsp; 说白了就是代码重复达到一定预先设置的值,&nbsp; 资源重复达到预先设定的值</p>

<p>&nbsp;</p>

<h1>什么是代码?</h1>

<p>&nbsp;</p>

<p>技术对苹果而言,&nbsp; 你眼中的代码对苹果来说可能不是,&nbsp; 你要记住, 产生符号的代码 才能叫做代码. 比如你的vue, js , 不会产生符号虽然是你眼中的代码, 但是对苹果来说不是</p>

<p>&nbsp;</p>

<p>什么样的语言会产生符号, 一定是编译型语言, 比如 oc , swift , c++, 这些. 苹果不限制开发者使用什么语言来开发他的APP,但是检测标准始终都是统一的, 不会因为什么app 使用了不同的语言来开发,&nbsp; 而更换不同的审核标准</p>

<p>&nbsp;</p>

<h1>什么是资源?</h1>

<p>png, jpg, mp3,mp4, 这些都属于资源,&nbsp; 如果你的资源哈希重复, 那么是锁定相似工程的最快的一种指标或者说是方式,</p>

<p>那么这里会引申出来一个重要的问题,&nbsp; &nbsp;你写的.js&nbsp; &nbsp;.jc.&nbsp; 到底是什么?&nbsp;</p>

<p>没错 你写的代码编译出来的那个js&nbsp; 就是资源文件</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>苹果如何对比代码?&nbsp;</h1>

<p>自然是你的主二进制和所有动态库的集成,&nbsp; 有的开发者认为不会对比动态库<br>
<br>
这里先介绍一下什么是动态库, 不然有的小白看不懂,&nbsp; &nbsp;记住一个核心判断依据, 记住这一条即可<br>
<br>
<br>
只要你的IPA解开后 , 在framework文件夹下面的所有的库全是动态库<br>
<img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/65e4557e7c81bcc32ba6cbc33203ee01.png" style="max-width: 100%; height: auto; display: block;"></p>

<p>&nbsp;</p>

<p>那么很多动态库都是cocopods集成的,&nbsp; 当然cocopods中不一定集成的都是动态库,&nbsp; 这往往要看库的本身, 不是现在静态库的三方不多,&nbsp; &nbsp;大部分都是动态库,也就是三方库</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>那么有很多开发者问:<br>
&nbsp;</h1>

<p>1: 不都是再用一些三方框架么,&nbsp; 难道苹果这个也要对比么?</p>

<p>我直接告诉你, 必然会, 所有的二进制苹果都会对比</p>

<p>&nbsp;</p>

<p>2: 那比如我使用的三方库 和另一个人的三方库 恰巧重复了 那不是直接导致4.3a了么</p>

<p>&nbsp;</p>

<p>我直接告诉你, 不会, 这里稍微复杂一些, 我只说结论</p>

<p>&nbsp;</p>

<p>3: 有一些对静态库和动态库了解的一些开发者会问,&nbsp; 我是否可能以把我的主程序变成动态库, 或者把一些三方的动态库变成静态库 ,来逃脱苹果的审查和对比</p>

<p>我直接告诉你:没用 , 别瞎折腾</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<h1>&nbsp;</h1>

<h1>我们来看一组扫库对比</h1>

<p>这是一个4.3a的uniapp开发的APP&nbsp;</p>

<p><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/8668b7bd26b1602377bc8666be7d5768.png" style="max-width: 100%; height: auto; display: block;"></p>

<p>我们发现重复的代码在两万-三万级别,&nbsp; 资源重复也极高</p>

<h1>&nbsp;</h1>

<h1>我们来看一组cocos4.3a的app 扫库情况</h1>

<p>&nbsp;</p>

<h1><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/eb37e91d5d3448ae2d8b664398af5e95.png" style="max-width: 100%; height: auto; display: block;"></h1>

<h1>&nbsp;</h1>

<p>重复最高的代码达到了9万级别,资源命中一万多个, 没错 这个最高的彩蝶就是当前4.3a的马甲包<br>
&nbsp;</p>

<p>我重现了苹果的扫库过程 和 阈值设计, 你应该对苹果的4.3a的审查方式有一个初步的了解么?&nbsp;</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>遇到4.3a就找柏芝科技&nbsp;https://www.appstore.love/</p>

<p><img alt="" loading="eager" src="https://baizhi-1318151832.cos.ap-shanghai.myqcloud.com/images/8415be0c3ae4b6a0373c15e5ecdfbbf7.png" style="max-width: 100%; height: auto; display: block;"></p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p>&nbsp;</p>
