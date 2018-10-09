### 译者教程：

1. [如何参与翻译](https://github.com/EugeneLiu/translationCSAPP/wiki/%E5%A6%82%E4%BD%95%E5%8F%82%E4%B8%8E%E7%BF%BB%E8%AF%91)
2. [参与校对的正确姿势](https://github.com/EugeneLiu/translationCSAPP/wiki/%E5%8F%82%E4%B8%8E%E6%A0%A1%E5%AF%B9%E7%9A%84%E6%AD%A3%E7%A1%AE%E5%A7%BF%E5%8A%BF)
3. [译文排版规则指北](https://github.com/EugeneLiu/translationCSAPP/wiki/%E8%AF%91%E6%96%87%E6%8E%92%E7%89%88%E8%A7%84%E5%88%99%E6%8C%87%E5%8C%97)
4. [译者积分表](https://github.com/EugeneLiu/translationCSAPP/wiki/%E8%AF%91%E8%80%85%E7%A7%AF%E5%88%86%E8%A1%A8)
5. [积分兑换](https://github.com/EugeneLiu/translationCSAPP/wiki/%E7%A7%AF%E5%88%86%E5%85%91%E6%8D%A2)

---

## 参与制作 CSAPP 课程字幕

### 制作流程

> 使用 YouTube 自动生成的机器字幕为底稿调整时间轴，然后通过脚本将英文字幕翻译成中文进行校对

调整时间轴 —> 校对英文字幕 —> 翻译中文字幕 —> 精校 —> 压制 —> 发布

> 翻译中文字幕具体流程

参与翻译的同学会分配到一定的翻译任务，一般会是 1 个课时，或者某个课时的 200-500 轴的任务。接受任务的同学最好能在 1 周之内通过 pull request 的方式提交自己的成果。翻译中间有任何问题可以通过 issues 方式来沟通或者直接在群里沟通。

### 制作规范

* 时间轴尽量精确，每个句子的轴从第一个单词的发音开始
* 英文字幕，每个句子的首字母必须大写，结尾不需要句号
* 尽量删除重复的单词
* 中文字幕，使用[中文文案排版指北](https://github.com/mzlogin/chinese-copywriting-guidelines/blob/Simplified/README.md)规范
* 寄存器，字幕中提到的寄存器必须在寄存器名字前面加上百分号（%），寄存器的名字必须小写。比如：%rbx
* 幂指数，使用表达式 2^m 的形式表示2的m次幂
* 计算式子，字幕中直接使用数学式子代替英文单词，比如 1+2+4=7 代替 one plus two plus four equal seven

#### 制作软件

* 使用 [aegisub](http://www.aegisub.org/) 制作字幕
* 使用[小丸工具箱](https://maruko.appinn.me/)压制

#### 字幕字体

* 使用 [Noto Sans CJK SC](https://noto-website-2.storage.googleapis.com/pkgs/NotoSansCJKsc-hinted.zip) 作为中英文字体，Black 字重。（Noto Sans CJK SC 就是 思源黑体）
* 字体颜色待定

#### 协同工作

* 使用 Github 作为字幕文件管理仓库
* 使用 [forking 工作流](https://github.com/xirong/my-git/blob/master/git-workflow-tutorial.md#24-forking%E5%B7%A5%E4%BD%9C%E6%B5%81)
* 参与者需要 fork 该[项目](https://github.com/EugeneLiu/translationCSAPP),并告知准备参与的制作的内容。修改完成之后，需要发起 pull request 将代码合并到主项目

### 联系方式

* 个人邮箱：eugene.liujing.zh@gmail.com
* QQ 交流群：818970413

#### 具体分工

> 1 课时初步制作的 [B 站链接](https://www.bilibili.com/video/av24540152)

|        | 时间轴 | 英文校对 |                         中文校对                         |                       精校                       | 压制 | 发布 |
| ------ | :----: | :------: | :------------------------------------------------------: | :----------------------------------------------: | :--: | :--: |
| 1课时  | 已完成 |  已完成  |    已完成（ [@eggycat](https://github.com/EggyCat)）     | 已完成（[@eggycat](https://github.com/EggyCat)） |      |      |
| 2课时  | 已完成 |  已完成  |                      已完成（严FL）                      | 进行中（[@eggycat](https://github.com/EggyCat)） |      |      |
| 3课时  | 已完成 |  已完成  | 已完成（[@nukeexplode](https://github.com/nukeexplode)） |                                                  |      |      |
| 4课时  | 已完成 |  已完成  |                     进行中（Milton）                     |                                                  |      |      |
| 5课时  | 已完成 |  已完成  |    进行中（ [@eggycat](https://github.com/EggyCat)）     |                                                  |      |      |
| 6课时  | 已完成 |  已完成  |                       进行中（🌚）                        |                                                  |      |      |
| 7课时  | 已完成 |  已完成  | 已完成（[@ivylijingru](https://github.com/ivylijingru)） |                                                  |      |      |
| 8课时  | 已完成 |  已完成  |                     进行中（Coiby）                      |                                                  |      |      |
| 9课时  | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 10课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 11课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 12课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 13课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 14课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 15课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 16课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 17课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 18课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 19课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 20课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 21课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 22课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 23课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 24课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 25课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 26课时 | 已完成 |  已完成  |                                                          |                                                  |      |      |
| 27课时 |        |          |                                                          |                                                  |      |      |

---

> 如何兑换礼物：微信私聊管理员 **LeviDing**，发送 **`GitHub 用户名 + 礼物名称和数量 + 姓名 + 电话 + 收货地址`** 即可。啥？没有管理员微信？赶紧扫描 [**二维码**](http://oiiyyn1t0.bkt.clouddn.com/wechat-517010193.jpg) 添加吧，注意备注 **`译者礼物兑换`**。
>
> 没有想要的礼物？[联系管理员](https://github.com/leviding) 添加吧。

| 礼物 |
| :-: |
| ![](https://i.loli.net/2018/06/26/5b31fdff34370.png) |
| [掘金桌垫 80cm x 40cm x 0.4cm](https://i.loli.net/2018/06/26/5b31fdff34370.png) 10 积分 |

| 礼物 | 礼物 |
| :-: | :-: |
| ![](https://i.loli.net/2018/10/01/5bb1ad4e95e53.png) | ![](https://ws2.sinaimg.cn/large/006tNc79ly1fichp89vmoj31kw0ic42y.jpg) |
| [掘金纪念水杯](https://camo.githubusercontent.com/b1c9bf9b8ccb9006b4f31b7525e7bced956932e9/68747470733a2f2f7773322e73696e61696d672e636e2f6c617267652f303036744e6337396c7931666963686d63666c617a6a33316b7730743471636a2e6a7067) 5 积分 | [T 恤](https://camo.githubusercontent.com/fdfb71e524fbe03c8a969d5e5cc28d1550264f46/68747470733a2f2f7773322e73696e61696d672e636e2f6c617267652f303036744e6337396c793166696368703839766d6f6a33316b773069633432792e6a7067) 10 积分 |
| ![](https://ws2.sinaimg.cn/large/006tNc79ly1fichmkat5tj31kw0w6wjl.jpg) | ![](http://ww3.sinaimg.cn/large/006tNc79gw1fa0vfq069mj30dw0b6dgm.jpg) |
| [套头衫（秋冬款）](https://camo.githubusercontent.com/cddd2cb089999888ea36bbc92f906e42e0f91671/68747470733a2f2f7773322e73696e61696d672e636e2f6c617267652f303036744e6337396c7931666963686d6b617435746a33316b77307736776a6c2e6a7067) 20 积分 | [掘金限量版手机壳](http://gold.xitu.io) 6 积分 |
| ![](https://i.loli.net/2018/09/12/5b98bbebe4ae1.png) | ![](https://i.loli.net/2018/09/12/5b98bbbc2bcdc.png) |
| [掘金笔记本]() 8 积分  | [“比特币”/“掘金纪念币”]() 2 积分（不单发） |
| ![](https://i.loli.net/2018/09/12/5b98bd7867316.jpg) | ![](https://s1.ax2x.com/2018/09/12/5FJbiY.png) |
| [Google DIY 纸板音响](https://www.kickstarter.com/projects/axelpfaender/berlin-boombox?ref=category&ref=discovery&term=sound) 45 积分 | [Android 小人偶](https://s1.ax2x.com/2018/09/12/5FJbiY.png) 15 积分|
| ![](https://cdn.shopify.com/s/files/1/0051/4802/products/Octoplush_d76ba290-d65b-40b9-a675-cfc3afa76b6e_600x600.JPG) | ![](https://cdn.shopify.com/s/files/1/0051/4802/products/github_book_plushie-50_1024x1024.jpg) |
| [Octoplush](http://github.myshopify.com/products/octoplush) 30 积分 | [GitHub Activity Book](https://github.myshopify.com/products/github-activity-book) 7 积分 |
| ![](http://ww4.sinaimg.cn/large/675f4a91gw1f1bkxrvaq9j20dw0dsae4.jpg) | ![](http://oiklhfczu.bkt.clouddn.com/X%25$$%7B5O41GE45ON%7D6R9%29MZE.png) |
| [GitHub 贴纸（4 选 1）](https://github.myshopify.com/products/octodex-sticker-packs) 5 积分 | [树莓派 3 官方套餐]() 55 积分 |
| ![](http://ww4.sinaimg.cn/large/675f4a91gw1f1bltth077j20dw0dwq4p.jpg) | ![](http://ww1.sinaimg.cn/large/675f4a91gw1f1blxqiuckj20dw0dw3zb.jpg) |
| Github Micro 账号/月 7 积分 | Google Play 开发者账号 25 积分 |
| ![](http://ww1.sinaimg.cn/large/675f4a91gw1f5i1sjvofwj20dw0dwmxp.jpg) | ![](http://ww3.sinaimg.cn/large/006tNc79gw1fa0vcud042j30dw0dwdgk.jpg) |
| [守望屁股畅玩版](https://www.battlenet.com.cn/shop/zh/product/overwatch) 30 积分 | [守望屁股典藏版](https://www.battlenet.com.cn/shop/zh/product/overwatch-origins) 50 积分 |
| ![](http://ww4.sinaimg.cn/large/675f4a91gw1f1bl1g3qgtj20dw0dw0u3.jpg) | ![](http://ww3.sinaimg.cn/large/675f4a91gw1f1bm0mmihtj20dw0dwaar.jpg) |
| ~[Octocat 章鱼猫（小/大）](https://github.myshopify.com/products/octocat-figurine) 15 / 30 积分~ 暂无 | iTunes 开发者账号 99 积分 |
| ![](http://oiklhfczu.bkt.clouddn.com/yunfuwuqi.png) | ![](http://ww1.sinaimg.cn/large/006tNc79gw1fa0vyf8hlmj30dw0dwabd.jpg) |
| [云服务器/月]() 15-30 积分 | 未完待续 |
