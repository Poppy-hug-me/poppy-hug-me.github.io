---
title: 网络渗透测试作业：Pikachu 靶场（六）CSRF 的三种防护
date: 2026-12-01 18:30:00
categories:
  - 学习笔记
tags:
  - 网络安全
  - 网络渗透测试
  - CSRF
---

XSS 那几关做完，我以为 CSRF 也差不多，反正都是「往页面里塞点东西」。真做起来才发现完全是另一个路子。

XSS 的核心是让页面执行我的代码，CSRF 的核心是让受害者的浏览器替我发一个请求。前者需要注入点，后者连注入点都不需要。

更别扭的是攻击者的身份。这三关里他从头到尾没有任何凭证，没有密码，没有 cookie，也没登录过，只是把一条链接或者一个页面送到受害者面前。

三关的递进也很清楚：无防护 → 改成 POST → 加一次性 token。做完之后大概能看清防护是一层层加上去的，每一层堵住了什么、又没堵住什么。

实验还是在自己的虚拟机内网里完成，没有碰公网或者别人的站点。

<!-- more -->

## 一、先想明白：为什么攻击者自己发请求没用

这是我最开始卡住的地方。参数我都知道，为什么不能直接用工具发过去？

答案在身份上。服务端认人不看参数，看 cookie：

```php
update member set ... where username='{$_SESSION['csrf']['username']}'
```

`$_SESSION` 是服务端根据 `PHPSESSID` 这个 cookie 查出来的。攻击者手里没有受害者的 cookie，发一百次，`$_SESSION` 里都是空的，`where username=''` 一行都匹配不上。

所以他必须借受害者的浏览器。而浏览器有个改不掉的本性：只要请求的域名对得上，cookie 就自动带上，不问原因。

这就是 CSRF 能成立的全部基础。

## 二、CSRF(get)：一条 URL 就能改资料

### 2.1 先拿一个「模板」

进 `csrf_get.php` 之前得先登录。这里踩了个坑，拿 `admin/123456` 死活登不上。

后来读源码才发现，这关查的是 `member` 表，不是 `users` 表：

```php
$query="select * from member where username='$username' and pw=md5('$password')";
```

`admin` 这个账号根本不在 `member` 表里。查了一下，表里有 7 个用户，密码全是 `123456`（md5 就是 `e10adc3949ba59abbe56e057f20f883e`）。换成 `vince/123456` 就进去了。

这件事的教训是：登录失败不一定是密码错，也可能是查错了表。与其在登录框里反复试，不如直接看源码或者查库。

### 2.2 抓一条真实的修改请求

登录后是个人信息表单，能改性别、手机、住址、邮箱。随手把手机改成 `119` 提交，然后去 F12 的网络面板看那条请求：

```text
GET csrf_get_edit.php?sex=boy&phonenum=119&add=chain&email=vince@pikachu.com&submit=submit
```

状态 302，说明改成功了。

![网络面板里那条 GET，五个参数全在 URL 上，没有 token 也没有签名](/img/pikachu-06-get-request.png)

这条 URL 就是攻击模板。它包含的东西全是我能自己编的：接口地址、五个参数名、五个参数值。没有 token，没有时间戳，也没有签名。

### 2.3 改值，然后让浏览器替我发

把三个值换掉：

```text
...?sex=boy&phonenum=66666666&add=hacked&email=hacked@evil.com&submit=submit
```

新开一个标签，粘进去，回车。页面跳一下，回信息页一看，手机变成 `66666666`，住址 `hacked`，邮箱 `hacked@evil.com`。

![改完之后回信息页，资料全是攻击者填的值](/img/pikachu-06-get-success.png)

整个过程我没有输过密码，也没有经过登录页。

更狠的做法是把它藏进图片：

```html
<img src="http://localhost/pikachu/vul/csrf/csrfget/csrf_get_edit.php?sex=boy&phonenum=110&add=chain&email=vince@pikachu.com&submit=submit">
```

访问这个页面，屏幕上只有一张加载失败的破图标。但数据已经被改了，受害者什么都没点。

### 2.4 参数名那个坑，值得单独说

中间有一次攻击「失败」了：请求返回 200，页面正常渲染，但数据库里的值一点没变。

查源码才发现，住址那个参数的 name 是 `add`，不是 `address`：

```php
if($_GET['sex']!=null && $_GET['phonenum']!=null && $_GET['add']!=null && $_GET['email']!=null){
```

我按常规猜了 `address`，于是 `$_GET['add']` 是 null，四个非空判断过不了，整段 update 一行都没执行。页面照常返回，看起来就像「攻击没生效」。

这个靶场的参数名被改过，后面 token 那关更离谱，字段名干脆是随机的。所以有一条得记住：

> 参数名只能抄，不能猜。在页面上正常操作一次，去网络面板看真实请求，照抄。

### 2.5 判断成功别只看页面

还有一次更迷惑：页面显示的还是旧手机号，我以为没改成功。结果查数据库，值早就变了，是浏览器缓存了旧页面。

所以判断这种「数据被改」的操作，最可信的判据是数据库里的实际值，不是页面显示什么。页面会因为缓存、跳转、甚至服务端的幂等判断而骗人。

![直接查数据库，三个字段都已经是攻击者填的值](/img/pikachu-06-get-db.png)

## 三、CSRF(post)：改成 POST 就安全了吗

这关接口换成了 `csrf_post_edit.php`，请求方法变成 POST。参数一样，还是五个，还是没有 token，状态还是 302。

`<img>` 发不出 POST，这是浏览器规范定的，所以「一张图就能打」这条路确实被封了。

但换成「一个页面」，照样能打。

### 3.1 自动提交的表单

在 `C:/phpstudy_pro/WWW/` 下建一个 `csrf_post.html`：

```html
<form id="f" action="http://localhost/pikachu/vul/csrf/csrfpost/csrf_post_edit.php" method="POST">
  <input type="hidden" name="sex" value="boy">
  <input type="hidden" name="phonenum" value="13999999999">
  <input type="hidden" name="add" value="pwned">
  <input type="hidden" name="email" value="pwned@evil.com">
  <input type="hidden" name="submit" value="submit">
</form>
<script>document.getElementById('f').submit()</script>
```

受害者打开这个页面，屏幕一闪，表单自己提交了，带着他的 cookie。结果和 GET 那关一模一样。

![自动提交的表单跑完之后，住址和邮箱都变成了 pwned](/img/pikachu-06-post-result.png)

所以 POST 的作用不是「从能打变成打不了」，而是「从贴一张图，变成要做一个页面」。门槛抬高了，性质没变。

### 3.2 一个害我卡了半小时的坑

第一次写这个 PoC，页面完全没反应，停在「正在加载图片」，服务端连一条请求都没收到。

打开控制台才看到：

```text
TypeError: f.submit is not a function
```

原因是表单里有个 `<input name="submit">`。浏览器会把表单里有 name 的控件挂到 form 对象上，于是 `form.submit` 不再是方法，而是那个 input 元素。元素当然不能当函数调用。

改法是绕过这个被覆盖的属性：

```javascript
HTMLFormElement.prototype.submit.call(f);
```

或者用 `f.requestSubmit()`，名字不一样，不会被覆盖。

这个坑挺隐蔽，而且很多在线的 CSRF PoC 生成器也没处理好。如果目标表单的按钮刚好叫 `submit`，生成出来的代码就是跑不通的。

## 四、CSRF(token)：这次是真的打不动了

第三关的接口是 `token_get_edit.php`，方法又变回 GET，参数多了一个 `token`。

```text
...&token=437026b0ea5332a16e124297376&submit=submit
```

27 位十六进制，看着像随机串。这枚值不是固定的，页面每次渲染时现场生成，塞在表单的隐藏域里：

```html
<input type="hidden" name="token" value="437026b0ea5332a16e124297376">
```

因为表单是 GET 提交，它不会出现在地址栏上，想拿到只能去源码里翻。这一步挺关键，它决定了「取票」本身就是一次需要登录态的操作。

### 4.1 两个对照实验

第一次，用这枚刚取到的 token，手机填 `13000000001`、住址 `test1`：

```text
...?sex=boy&phonenum=13000000001&add=test1&email=test1@qq.com&token=437026b0ea5332a16e124297376&submit=submit
```

回车之后页面一句话都没说，既没有「修改成功」，也没有报错，只是重新渲染出一张空白表单。我一度以为没打成。回信息页 `token_get.php` 才看到：手机已经是 `13000000001`，住址 `test1`，邮箱 `test1@qq.com`。

数据落了，只是没人通知我。这个细节后面单独说，它是这一关最容易误判的地方。

第二次，同一个 token，一个字都不动，只把三个参数值换成 `13000000009` / `test9` / `test9@qq.com`。

结果还是一张空白表单，还夹着两行 warning。回信息页，手机仍然是 `13000000001`。

同一张票，第一次改得动，第二次连门都进不去。

两次请求在地址栏里长得几乎一样：同一个接口、同一组参数名，连 token 都是同一串 27 个字符。攻击者能伪造到这一步，也到此为止了。

![同一 token 第二次提交，返回的是一张空白表单加两行 warning](/img/pikachu-06-token-reuse.png)

### 4.2 一个必须踩过才知道的坑：这一关的返回页面会骗人

`token_get_edit.php` 处理完 GET 参数之后不会停下来展示结果，而是继续往下走「渲染编辑表单」那段代码。那段代码里有一行：

```php
$row = mysqli_fetch_array($res, MYSQL_ASSOC);
```

`MYSQL_ASSOC` 这个常量在 PHP 7 就被删掉了。PHP 把它当成未定义常量，取它的名字当字符串 `'MYSQL_ASSOC'` 塞进第二个参数（那个位置要的是 `MYSQLI_ASSOC` 这个整数），于是直接报 warning 并返回 null。整行用户数据读不出来，页面就成了这样：

- 标题变成 `hello,,欢迎来到个人会员中心`，用户名那块是空的
- 姓名、性别、手机、住址、邮箱五个框全空

```text
Warning: Use of undefined constant MYSQL_ASSOC - assumed 'MYSQL_ASSOC'
Warning: mysqli_fetch_array() expects parameter 2 to be int, string given
```

要命的地方在于：这段渲染代码成功也走它，失败也走它。所以你打完这一关，看到的东西永远是一张空白表单，成功和失败在外观上完全一样。

> 判断这一关的成败，唯一可信的判据是 `token_get.php` 里的数据，不是返回页面。

顺带一个操作提醒：这张空白表单上的 submit 按钮千万别点。字段是空的，一点就把 `vince` 的资料全清空了，要打只能拼 URL。

### 4.3 为什么这次打不动

攻击者需要凑三样东西：

| 需要 | 能不能拿到 |
|---|---|
| 接口地址 | 能，读源码就有 |
| 参数名和值 | 能，抓包就有 |
| 这一次有效的 token | 不能 |

拿不到的原因不是它长，而是三个属性同时成立：

- 随机：没有规律可推
- 绑定会话：只发给当前这个浏览器
- 一次性：用过即废，重放无效

攻击者的页面在别的域，想读靶场页面的 DOM 会被同源策略拦死，他连「看见」这一步都做不到。

### 4.4 换个 token 过去，一样打不动

把打成功过的那条 URL 原封不动留着，只把 token 换成另一串，不管是瞎编的、还是用过一次的，结果都一样：屏幕上一张破图，或者一张空白表单，数据原地不动。

```html
<img src="http://localhost/pikachu/vul/csrf/csrftoken/token_get_edit.php?sex=boy&phonenum=13800000000&add=attacked&email=attacked@evil.com&token=00000000000000000000000000&submit=submit">
```

回到信息页看，手机还是 `13000000001`，住址还是 `test1`，一个字符都没变。

![token 换掉之后回信息页，数据纹丝不动](/img/pikachu-06-token-fail.png)

这条 img 和 4.1 里成功的那条，唯一差别就是那 27 个字符。同样五个参数、同一个接口、同一个已登录的浏览器。

所以这一关的结论只能用排除法得出来：不是接口藏得深，也不是参数名猜不到，卡死的就是那 27 个字符。而它们恰好是攻击者唯一拿不到的东西。

### 4.5 一个抄错 token 的小插曲

中间有一次我以为 token 能重复用，其实是手抄的时候多抄了一位。长度对不上，服务端比对失败，页面重新渲染成空白表单。

这类值只能复制粘贴。27 个十六进制字符，人眼根本分辨不出来，多一位少一位都看不出来。

## 五、三关横向对比

| 关卡 | 防护手段 | 攻击结果 | 堵住了什么 | 没堵住什么 |
|---|---|---|---|---|
| get | 无 | 成功 | 无 | 全部 |
| post | 改成 POST | 成功 | `<img>` 这类自动 GET | 页面里的自动提交表单 |
| token | 一次性随机 token | 失败 | 参数伪造 | 无 |

一句话概括：POST 只提高了攻击成本，token 才是真正切断了攻击链。

## 六、还有一个现实因素：SameSite

做实验时把攻击页放在 `C:/phpstudy_pro/WWW/` 下，访问地址是 `http://localhost/csrf_post.html`，和靶场同站。严格说这不算「跨站」，但靶场没有来源校验，所以照样能打。

真实环境里还有一层浏览器默认策略：没有显式设置 `SameSite` 的 cookie，Chrome 默认按 `Lax` 处理。

| 请求类型 | Lax 下带 cookie 吗 |
|---|---|
| 顶级导航（点链接、地址栏回车） | 带 |
| 跨站 POST 表单自动提交 | 不带 |
| 跨站 `<img>` GET | 不带 |

也就是说，有些「打不动」并不是应用防住了，而是浏览器替你挡了。这两件事要分清，否则容易高估目标的安全性。

## 七、修复思路

CSRF 的修复不是单点，得几层一起上：

1. 写操作一律用 POST，不要用 GET 改数据。GET 按规范是只读的，浏览器才允许它被 img、link 随便触发
2. 加一次性 token，绑定 session，校验后立即销毁
3. 校验来源：检查 `Referer` 或 `Origin` 头，拒绝跨站来源
4. cookie 加 `SameSite=Lax` 或 `Strict`，`HttpOnly` 也加上
5. 关键操作做二次确认（重新输密码、短信验证码），改密码、转账这类操作尤其需要
6. token 放请求体，不要放 URL。URL 会进浏览器历史、服务器日志，还可能通过 `Referer` 泄露给第三方

## 八、踩坑清单

按踩到的顺序整理，方便以后回头查：

| 坑 | 现象 | 原因 |
|---|---|---|
| 用 `users` 表的账号登录 `member` 表的页面 | 提示密码错误 | 查错表了，这关用的是 `member` |
| 参数名猜成 `address` | 请求 200，数据没变 | 真实参数名是 `add`，判空导致 update 不执行 |
| 页面显示旧值 | 以为攻击失败 | 浏览器缓存，实际数据库已改 |
| PoC 完全不提交 | 页面停在原地 | `name="submit"` 覆盖了 `form.submit` 方法 |
| token 手抄错一位 | 以为 token 可复用 | 长度对不上，比对失败 |
| token 关编辑页字段全空 | 以为会话失效、数据被清 | PHP 7 删了 `MYSQL_ASSOC`，整行读不出来 |
| 页面没提示就当失败 | 差点白打一遍 | 这关成功也不提示，得回信息页看数据 |

## 九、小结

这三关做完，我对 CSRF 的理解从「伪造请求」变成了一句更具体的话：

> CSRF 的防线不在攻击者能不能构造请求，而在服务端能不能分辨请求的来意。

构造这一端，攻击者永远占优，因为浏览器天生帮他。所以防守只能在服务端做：给一个他拿不到的值（token），或者从协议层拦掉不该带的 cookie（SameSite）。

前面 XSS 和这里的 CSRF 其实是连着的一对：XSS 借的是「页面执行我的代码」，CSRF 借的是「浏览器自动带 cookie」。一个要防输入，一个要防来源。

下一块打算做 SQL 注入，那又是另一套思路了，不再是让浏览器替我做事，而是让数据库替我说出它不该说的话。
