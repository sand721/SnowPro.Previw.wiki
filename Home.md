<html>
<body>
<!--StartFragment--><p data-start="0" data-end="213" class="">Модуль <code data-start="7" data-end="41">**SnowPro.Shared.ServiceLogger**</code> реализует <strong data-start="52" data-end="74">собственный логгер</strong> с применением шаблона <strong data-start="97" data-end="123">Наблюдатель (Observer)</strong>, а также обёртку над <code data-start="145" data-end="154">Serilog</code> для централизованного логирования. Разберём его по частям:</p>
<hr data-start="215" data-end="218" class="">
<h2 data-start="220" data-end="256" class="">🔧 1. Интерфейс: <code data-start="240" data-end="256">IServiceLogger</code></h2>
<pre class="overflow-visible!" data-start="258" data-end="579"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">csharp</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-csharp"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title">IServiceLogger</span></span><span> : </span><span><span class="hljs-title">IObservable</span></span><span>&lt;</span><span><span class="hljs-title">ServiceLogMessage</span></span><span>&gt;
{
    </span><span><span class="hljs-function"><span class="hljs-keyword">void</span></span></span><span> </span><span><span class="hljs-title">LogError</span></span><span>(</span><span><span class="hljs-params">Exception exception, <span class="hljs-built_in">string</span></span></span><span> message);
    </span><span><span class="hljs-function"><span class="hljs-keyword">void</span></span></span><span> </span><span><span class="hljs-title">LogError</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-built_in">string</span></span></span><span> message);
    </span><span><span class="hljs-function"><span class="hljs-keyword">void</span></span></span><span> </span><span><span class="hljs-title">LogWarning</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-built_in">string</span></span></span><span> message);
    </span><span><span class="hljs-function"><span class="hljs-keyword">void</span></span></span><span> </span><span><span class="hljs-title">LogInformation</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-built_in">string</span></span></span><span> message);
    </span><span><span class="hljs-function"><span class="hljs-keyword">void</span></span></span><span> </span><span><span class="hljs-title">LogDebug</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-built_in">string</span></span></span><span> message);
    </span><span><span class="hljs-function"><span class="hljs-keyword">void</span></span></span><span> </span><span><span class="hljs-title">LogTrace</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-built_in">string</span></span></span><span> message);
}
</span></span></code></div></div></pre>
<ul data-start="581" data-end="858">
<li data-start="581" data-end="677" class="">
<p data-start="583" data-end="677" class="">Расширяет <code data-start="593" data-end="625">IObservable&lt;ServiceLogMessage&gt;</code>, позволяя подписчикам получать события логирования.</p>
</li>
<li data-start="678" data-end="766" class="">
<p data-start="680" data-end="766" class="">Предоставляет привычные методы логирования (<code data-start="724" data-end="731">Error</code>, <code data-start="733" data-end="739">Info</code>, <code data-start="741" data-end="748">Debug</code>, <code data-start="750" data-end="757">Trace</code> и т.д.).</p>
</li>
<li data-start="767" data-end="858" class="">
<p data-start="769" data-end="858" class="">Используется как <strong data-start="786" data-end="795">фасад</strong> для других компонентов: централизует логирование в приложении.</p>
</li>
</ul>
<hr data-start="860" data-end="863" class="">
<h2 data-start="865" data-end="910" class="">🧠 2. Основная реализация: <code data-start="895" data-end="910">ServiceLogger</code></h2>
<pre class="overflow-visible!" data-start="912" data-end="1547"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">csharp</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-csharp"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title">ServiceLogger</span></span><span> : </span><span><span class="hljs-title">IServiceLogger</span></span><span>
{
    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">readonly</span></span><span> HashSet&lt;IObserver&lt;ServiceLogMessage&gt;&gt; _subscribers = [];

    </span><span><span class="hljs-function"><span class="hljs-keyword">public</span></span></span><span> IDisposable </span><span><span class="hljs-title">Subscribe</span></span><span>(</span><span><span class="hljs-params">IObserver&lt;ServiceLogMessage&gt; observer</span></span><span>)
    {
        </span><span><span class="hljs-keyword">if</span></span><span> (!_subscribers.Contains(observer))
            _subscribers.Add(observer);

        </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-keyword">new</span></span><span> UnSubscriber(_subscribers, observer);
    }

    </span><span><span class="hljs-function"><span class="hljs-keyword">private</span></span></span><span> </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title">Log</span></span><span>(</span><span><span class="hljs-params"><span class="hljs-built_in">string</span></span></span><span> message, ServiceLogType logType)
    {
        </span><span><span class="hljs-keyword">foreach</span></span><span> (</span><span><span class="hljs-keyword">var</span></span><span> subscriber </span><span><span class="hljs-keyword">in</span></span><span> _subscribers)
            subscriber?.OnNext(</span><span><span class="hljs-keyword">new</span></span><span> ServiceLogMessage(message, logType));
    }

    </span><span><span class="hljs-comment">// публичные методы логирования: LogError, LogInformation, и т.д.</span></span><span>
}
</span></span></code></div></div></pre>
<ul data-start="1549" data-end="1782">
<li data-start="1549" data-end="1628" class="">
<p data-start="1551" data-end="1628" class="">Хранит список подписчиков (<code data-start="1578" data-end="1592">_subscribers</code>) и нотифицирует их при логировании.</p>
</li>
<li data-start="1629" data-end="1705" class="">
<p data-start="1631" data-end="1705" class="">Использует <code data-start="1642" data-end="1661">ServiceLogMessage</code> — простой <code data-start="1672" data-end="1680">record</code> с <code data-start="1683" data-end="1692">Message</code> и <code data-start="1695" data-end="1704">LogType</code>.</p>
</li>
<li data-start="1706" data-end="1782" class="">
<p data-start="1708" data-end="1782" class="">Каждый вызов <code data-start="1721" data-end="1732">LogX(...)</code> вызывает <code data-start="1742" data-end="1752">Log(...)</code>, который рассылает сообщение.</p>
</li>
</ul>
<hr data-start="1784" data-end="1787" class="">
<h2 data-start="1789" data-end="1818" class="">🔗 3. Класс <code data-start="1804" data-end="1818">UnSubscriber</code></h2>
<pre class="overflow-visible!" data-start="1820" data-end="2096"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">csharp</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-csharp"><span><span><span class="hljs-keyword">internal</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title">UnSubscriber</span></span><span> : </span><span><span class="hljs-title">IDisposable</span></span><span>
{
    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">readonly</span></span><span> HashSet&lt;IObserver&lt;ServiceLogMessage&gt;&gt; _subscribers;
    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">readonly</span></span><span> IObserver&lt;ServiceLogMessage&gt; _subscriber;

    </span><span><span class="hljs-function"><span class="hljs-keyword">public</span></span></span><span> </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title">Dispose</span></span><span>()
    {
        _subscribers.Remove(_subscriber);
    }
}
</span></span></code></div></div></pre>
<ul data-start="2098" data-end="2200">
<li data-start="2098" data-end="2200" class="">
<p data-start="2100" data-end="2200" class="">Управляет <strong data-start="2110" data-end="2135">удалением подписчиков</strong>, когда отписка происходит (например, через <code data-start="2179" data-end="2186">using</code> или вручную).</p>
</li>
</ul>
<hr data-start="2202" data-end="2205" class="">
<h2 data-start="2207" data-end="2237" class="">📦 4. Обёртка: <code data-start="2225" data-end="2237">LogWrapper</code></h2>
<pre class="overflow-visible!" data-start="2239" data-end="3096"><div class="contain-inline-size rounded-md border-[0.5px] border-token-border-medium relative bg-token-sidebar-surface-primary"><div class="flex items-center text-token-text-secondary px-4 py-2 text-xs font-sans justify-between h-9 bg-token-sidebar-surface-primary dark:bg-token-main-surface-secondary select-none rounded-t-[5px]">csharp</div><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-sidebar-surface-primary text-token-text-secondary dark:bg-token-main-surface-secondary flex items-center rounded-sm px-2 font-sans text-xs"><span class="" data-state="closed"><button class="flex gap-1 items-center select-none px-4 py-1" aria-label="Copy"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg>Copy</button></span><span class="" data-state="closed"><button class="flex items-center gap-1 px-4 py-1 select-none"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-xs"><path d="M2.5 5.5C4.3 5.2 5.2 4 5.5 2.5C5.8 4 6.7 5.2 8.5 5.5C6.7 5.8 5.8 7 5.5 8.5C5.2 7 4.3 5.8 2.5 5.5Z" fill="currentColor" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round"></path><path d="M5.66282 16.5231L5.18413 19.3952C5.12203 19.7678 5.09098 19.9541 5.14876 20.0888C5.19933 20.2067 5.29328 20.3007 5.41118 20.3512C5.54589 20.409 5.73218 20.378 6.10476 20.3159L8.97693 19.8372C9.72813 19.712 10.1037 19.6494 10.4542 19.521C10.7652 19.407 11.0608 19.2549 11.3343 19.068C11.6425 18.8575 11.9118 18.5882 12.4503 18.0497L20 10.5C21.3807 9.11929 21.3807 6.88071 20 5.5C18.6193 4.11929 16.3807 4.11929 15 5.5L7.45026 13.0497C6.91175 13.5882 6.6425 13.8575 6.43197 14.1657C6.24513 14.4392 6.09299 14.7348 5.97903 15.0458C5.85062 15.3963 5.78802 15.7719 5.66282 16.5231Z" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path><path d="M14.5 7L18.5 11" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"></path></svg>Edit</button></span></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-csharp"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title">LogWrapper</span></span><span>
{
    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">static</span></span><span> </span><span><span class="hljs-keyword">readonly</span></span><span> </span><span><span class="hljs-built_in">object</span></span><span> _locker = </span><span><span class="hljs-keyword">new</span></span><span> ();

    </span><span><span class="hljs-function"><span class="hljs-keyword">public</span></span></span><span> </span><span><span class="hljs-title">LogWrapper</span></span><span>(</span><span><span class="hljs-params">Serilog.ILogger logger, IServiceLogger serviceLogger</span></span><span>)
    {
        serviceLogger.Subscribe(</span><span><span class="hljs-keyword">new</span></span><span> Observer(logger));
    }

    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">sealed</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title">Observer</span></span><span> : </span><span><span class="hljs-title">IObserver</span></span><span>&lt;</span><span><span class="hljs-title">ServiceLogMessage</span></span><span>&gt;
    {
        </span><span><span class="hljs-function"><span class="hljs-keyword">public</span></span></span><span> </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title">OnNext</span></span><span>(</span><span><span class="hljs-params">ServiceLogMessage <span class="hljs-keyword">value</span></span></span><span>)
        {
            </span><span><span class="hljs-keyword">lock</span></span><span> (_locker)
            {
                </span><span><span class="hljs-keyword">switch</span></span><span> (</span><span><span class="hljs-keyword">value</span></span><span>.LogType)
                {
                    </span><span><span class="hljs-keyword">case</span></span><span> ServiceLogType.Information:
                        _logger.Information(</span><span><span class="hljs-keyword">value</span></span><span>.Message); </span><span><span class="hljs-keyword">break</span></span><span>;
                    </span><span><span class="hljs-keyword">case</span></span><span> ServiceLogType.Warning:
                        _logger.Warning(</span><span><span class="hljs-keyword">value</span></span><span>.Message); </span><span><span class="hljs-keyword">break</span></span><span>;
                    </span><span><span class="hljs-keyword">case</span></span><span> ServiceLogType.Error:
                        _logger.Error(</span><span><span class="hljs-keyword">value</span></span><span>.Message); </span><span><span class="hljs-keyword">break</span></span><span>;
                }
            }
        }
    }
}
</span></span></code></div></div></pre>
<ul data-start="3098" data-end="3335">
<li data-start="3098" data-end="3138" class="">
<p data-start="3100" data-end="3138" class="">Связывает <code data-start="3110" data-end="3125">ServiceLogger</code> с <code data-start="3128" data-end="3137">Serilog</code>.</p>
</li>
<li data-start="3139" data-end="3236" class="">
<p data-start="3141" data-end="3236" class="">Создаёт внутренний <code data-start="3160" data-end="3170">Observer</code>, подписывается и обрабатывает входящие сообщения через <code data-start="3226" data-end="3235">Serilog</code>.</p>
</li>
<li data-start="3237" data-end="3335" class="">
<p data-start="3239" data-end="3335" class=""><code data-start="3239" data-end="3255">lock (_locker)</code> — синхронизация доступа, чтобы избежать коллизий при многопоточном логировании.</p>
</li>
</ul>
<hr data-start="3337" data-end="3340" class="">
<h2 data-start="3342" data-end="3384" class="">🧩 Используемые шаблоны проектирования:</h2>
<div class="group pointer-events-none relative flex justify-center *:pointer-events-auto"><span class="pointer-events-none absolute start-full top-4 z-10 hidden h-full w-fit ps-2 md:block" data-state="closed"><button class="hover:bg-token-main-surface-secondary text-token-text-secondary pointer-events-auto rounded-lg px-1 py-1 opacity-0 transition-opacity duration-200 group-focus-within:opacity-100 group-hover:opacity-100"><svg width="24" height="24" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" class="icon-md-heavy"><path fill-rule="evenodd" clip-rule="evenodd" d="M7 5C7 3.34315 8.34315 2 10 2H19C20.6569 2 22 3.34315 22 5V14C22 15.6569 20.6569 17 19 17H17V19C17 20.6569 15.6569 22 14 22H5C3.34315 22 2 20.6569 2 19V10C2 8.34315 3.34315 7 5 7H7V5ZM9 7H14C15.6569 7 17 8.34315 17 10V15H19C19.5523 15 20 14.5523 20 14V5C20 4.44772 19.5523 4 19 4H10C9.44772 4 9 4.44772 9 5V7ZM5 9C4.44772 9 4 9.44772 4 10V19C4 19.5523 4.44772 20 5 20H14C14.5523 20 15 19.5523 15 19V10C15 9.44772 14.5523 9 14 9H5Z" fill="currentColor"></path></svg></button></span><div class="tableContainer horzScrollShadows relative">
Шаблон | Где реализован
-- | --
Observer | ServiceLogger + Observer + IObservable<T>
Adapter | LogWrapper.Observer адаптирует ServiceLogMessage к Serilog
Singleton (вероятно) | ServiceLogger может быть зарегистрирован как singleton в DI
Facade | IServiceLogger абстрагирует внутреннюю реализацию

</div></div>
<hr data-start="3853" data-end="3856" class="">
<h2 data-start="3858" data-end="3882" class="">🎯 Назначение и плюсы</h2>
<ul data-start="3884" data-end="4189">
<li data-start="3884" data-end="3953" class="">
<p data-start="3886" data-end="3953" class="">✅ Централизованное логирование, легко интегрируемое в любые модули.</p>
</li>
<li data-start="3954" data-end="4051" class="">
<p data-start="3956" data-end="4051" class="">✅ Возможность <strong data-start="3970" data-end="3984">расширения</strong> (добавить других подписчиков, например, лог в файл, БД, телеграм).</p>
</li>
<li data-start="4052" data-end="4127" class="">
<p data-start="4054" data-end="4127" class="">✅ Отделение логики от инфраструктурных реализаций (<code data-start="4105" data-end="4114">Serilog</code> изолирован).</p>
</li>
<li data-start="4128" data-end="4189" class="">
<p data-start="4130" data-end="4189" class="">✅ Удобное тестирование и подмена логгера при необходимости.</p></li></ul><!--EndFragment-->
</body>
</html>
