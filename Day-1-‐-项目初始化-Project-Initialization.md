<html>
<body>
<!--StartFragment--><h1 data-start="96" data-end="137">🧩 Day 1 - 项目初始化 Project Initialization</h1>
<blockquote data-start="139" data-end="255">
<p data-start="141" data-end="255">记录项目第一天的环境搭建、结构设计、遇到的问题与解决方案。<br data-start="170" data-end="173">
A full record of Day 1 setup, environment configuration, errors and resolutions.</p>
</blockquote>
<hr data-start="257" data-end="260">
<h2 data-start="262" data-end="288">🎯 今日目标 / Today's Goals</h2>
<ul data-start="290" data-end="474">
<li data-start="290" data-end="337">
<p data-start="292" data-end="337">✅ 建立基础工程结构（<code data-start="303" data-end="325">services/api_gateway</code> + <code data-start="328" data-end="334">libs</code>）</p>
</li>
<li data-start="338" data-end="377">
<p data-start="340" data-end="377">✅ 配置 WSL2 + Python 3.10 + venv 虚拟环境</p>
</li>
<li data-start="378" data-end="416">
<p data-start="380" data-end="416">✅ 初始化 FastAPI 项目，创建 <code data-start="400" data-end="409">/health</code> 测试接口</p>
</li>
<li data-start="417" data-end="451">
<p data-start="419" data-end="451">✅ 完成 GitHub 仓库创建、分支、提交、PR、合并流程</p>
</li>
<li data-start="452" data-end="474">
<p data-start="454" data-end="474">✅ 整个项目在本地可启动 &amp; 可运行</p>
</li>
</ul>
<hr data-start="476" data-end="479">
<h2 data-start="481" data-end="511">🧱 环境配置 / Environment Setup</h2>
<h3 data-start="513" data-end="525">1️⃣ 系统环境</h3>
<ul data-start="526" data-end="600">
<li data-start="526" data-end="563">
<p data-start="528" data-end="563">Windows 10/11 + WSL2 (Ubuntu 22.04)</p>
</li>
<li data-start="564" data-end="585">
<p data-start="566" data-end="585">PyCharm（连接 WSL 解释器）</p>
</li>
<li data-start="586" data-end="600">
<p data-start="588" data-end="600">Git + GitHub</p>
</li>
</ul>
<h3 data-start="602" data-end="619">2️⃣ Python 安装</h3>
<p data-start="621" data-end="662">最初 Ubuntu 自带 3.8，版本太旧。<br data-start="643" data-end="646">
升级至 Python 3.10：</p>
<pre class="overflow-visible!" data-start="664" data-end="932"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>sudo apt update
sudo apt install -y build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm \
libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev \
liblzma-dev git
sudo apt install python3.10 python3.10-venv
</span></span></code></div></div></pre>
<p data-start="934" data-end="939">验证版本：</p>
<pre class="overflow-visible!" data-start="940" data-end="972"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>python3.10 --version
</span></span></code></div></div></pre>
<hr data-start="974" data-end="977">
<h3 data-start="979" data-end="996">3️⃣ 创建项目与虚拟环境</h3>
<pre class="overflow-visible!" data-start="998" data-end="1166"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span><span class="hljs-built_in">cd</span></span><span> ~/projects
git </span><span><span class="hljs-built_in">clone</span></span><span> https://github.com/gaozhen0523/rag-milvus-enterprise.git
</span><span><span class="hljs-built_in">cd</span></span><span> rag-milvus-enterprise
python3.10 -m venv .venv
</span><span><span class="hljs-built_in">source</span></span><span> .venv/bin/activate
</span></span></code></div></div></pre>
<hr data-start="1168" data-end="1171">
<h3 data-start="1173" data-end="1185">4️⃣ 安装依赖</h3>
<pre class="overflow-visible!" data-start="1187" data-end="1235"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>pip install fastapi uvicorn pydantic
</span></span></code></div></div></pre>
<p data-start="1237" data-end="1259">创建 <code data-start="1240" data-end="1258">requirements.txt</code>：</p>
<pre class="overflow-visible!" data-start="1260" data-end="1306"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>fastapi
uvicorn[standard]
pydantic
</span></span></code></div></div></pre>
<hr data-start="1308" data-end="1311">
<h3 data-start="1313" data-end="1331">5️⃣ PyCharm 设置</h3>
<ul data-start="1333" data-end="1457">
<li data-start="1333" data-end="1392">
<p data-start="1335" data-end="1392">打开项目目录 <code data-start="1342" data-end="1392">/home/gaozhen0523/projects/rag-milvus-enterprise</code></p>
</li>
<li data-start="1393" data-end="1433">
<p data-start="1395" data-end="1433">选择 WSL 的 Python 解释器 <code data-start="1415" data-end="1433">.venv/bin/python</code></p>
</li>
<li data-start="1434" data-end="1457">
<p data-start="1436" data-end="1457">解决 Git 访问错误（升级到 WSL2）</p>
</li>
</ul>
<hr data-start="1459" data-end="1462">
<h2 data-start="1464" data-end="1494">⚙️ 项目结构 / Project Structure</h2>
<pre class="overflow-visible!" data-start="1496" data-end="1712"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>rag-milvus-enterprise/
  ├── services/
  │     └── api<span class="hljs-emphasis">_gateway/
  │           ├── </span></span><span><span class="hljs-strong">__init__</span></span><span>.py
  │           └── main.py
  ├── libs/
  │     └── </span><span><span class="hljs-strong">__init__</span></span><span>.py
  ├── requirements.txt
  ├── README.md
  ├── LICENSE
</span></span></code></div></div></pre>
<hr data-start="1714" data-end="1717">
<h2 data-start="1719" data-end="1749">🚀 FastAPI 启动 / Run FastAPI</h2>
<p data-start="1751" data-end="1785">创建 <code data-start="1754" data-end="1784">services/api_gateway/main.py</code>：</p>
<pre class="overflow-visible!" data-start="1787" data-end="1949"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-python"><span><span><span class="hljs-keyword">from</span></span><span> fastapi </span><span><span class="hljs-keyword">import</span></span><span> FastAPI

app = FastAPI()

</span><span><span class="hljs-meta">@app.get(<span class="hljs-params"><span class="hljs-string">"/health"</span></span></span></span><span>)
</span><span><span class="hljs-keyword">def</span></span><span> </span><span><span class="hljs-title function_">health</span></span><span>():
    </span><span><span class="hljs-keyword">return</span></span><span> {</span><span><span class="hljs-string">"status"</span></span><span>: </span><span><span class="hljs-string">"ok"</span></span><span>, </span><span><span class="hljs-string">"message"</span></span><span>: </span><span><span class="hljs-string">"RAG Milvus API is running!"</span></span><span>}
</span></span></code></div></div></pre>
<p data-start="1951" data-end="1954">运行：</p>
<pre class="overflow-visible!" data-start="1955" data-end="2025"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>uvicorn services.api_gateway.main:app --reload --port 8000
</span></span></code></div></div></pre>
<p data-start="2027" data-end="2068">访问：<br>
👉 <a data-start="2034" data-end="2062" rel="noopener" target="_new" class="decorated-link cursor-pointer">http://localhost:8000/health<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a><br data-start="2062" data-end="2065">
返回：</p>
<pre class="overflow-visible!" data-start="2069" data-end="2135"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-json"><span><span><span class="hljs-punctuation">{</span></span><span><span class="hljs-attr">"status"</span></span><span><span class="hljs-punctuation">:</span></span><span><span class="hljs-string">"ok"</span></span><span><span class="hljs-punctuation">,</span></span><span><span class="hljs-attr">"message"</span></span><span><span class="hljs-punctuation">:</span></span><span><span class="hljs-string">"RAG Milvus API is running!"</span></span><span><span class="hljs-punctuation">}</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2137" data-end="2140">
<h2 data-start="2142" data-end="2170">🧩 Git 工作流 / Git Workflow</h2>
<pre class="overflow-visible!" data-start="2172" data-end="2352"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git checkout -b feature/api-gateway-init
git add .
git commit -m </span><span><span class="hljs-string">"Day 1: Init FastAPI service structure and health endpoint"</span></span><span>
git push -u origin feature/api-gateway-init
</span></span></code></div></div></pre>
<p data-start="2354" data-end="2363">GitHub 上：</p>
<ul data-start="2364" data-end="2461">
<li data-start="2364" data-end="2383">
<p data-start="2366" data-end="2383">创建 Pull Request</p>
</li>
<li data-start="2384" data-end="2448">
<p data-start="2386" data-end="2448">标题：<code data-start="2389" data-end="2446">Day 1: Init FastAPI project structure + health endpoint</code></p>
</li>
<li data-start="2449" data-end="2461">
<p data-start="2451" data-end="2461">合并到 <code data-start="2455" data-end="2461">main</code></p>
</li>
</ul>
<p data-start="2463" data-end="2468">本地同步：</p>
<pre class="overflow-visible!" data-start="2469" data-end="2558"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>git checkout main
git pull origin main
git branch -d feature/api-gateway-init
</span></span></code></div></div></pre>
<hr data-start="2560" data-end="2563">
<h2 data-start="2565" data-end="2598">⚠️ 遇到的问题与解决办法 / Issues &amp; Fixes</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
问题 | 原因 | 解决方法
-- | -- | --
python3.10: command not found | 系统默认 3.8 | 手动安装 Python3.10
ModuleNotFoundError: services.api_gateway | 目录结构错误 | 把 main.py 移入 services/api_gateway
PyCharm 无法识别虚拟环境 | 未选中 .venv/bin/python | 重新设置解释器路径
Git WSL 无法使用 | 运行在 WSL1 | 升级到 WSL2 ✅
Git 提示 CRLF/LF | 换行符冲突 | git config --global core.autocrlf true ✅

</div></div>
<hr data-start="2980" data-end="2983">
<h2 data-start="2985" data-end="3004">✅ 今日成果 / Results</h2>
<ul class="contains-task-list" data-start="3006" data-end="3144">
<li class="task-list-item" data-start="3006" data-end="3022">
<p data-start="3012" data-end="3022"><input disabled="" type="checkbox" checked=""> 项目结构创建完成</p>
</li>
<li class="task-list-item" data-start="3023" data-end="3053">
<p data-start="3029" data-end="3053"><input disabled="" type="checkbox" checked=""> FastAPI <code data-start="3037" data-end="3046">/health</code> 启动成功</p>
</li>
<li class="task-list-item" data-start="3054" data-end="3097">
<p data-start="3060" data-end="3097"><input disabled="" type="checkbox" checked=""> 环境（Python3.10 + venv + PyCharm）配置成功</p>
</li>
<li class="task-list-item" data-start="3098" data-end="3120">
<p data-start="3104" data-end="3120"><input disabled="" type="checkbox" checked=""> GitHub PR 合并成功</p>
</li>
<li class="task-list-item" data-start="3121" data-end="3144">
<p data-start="3127" data-end="3144"><input disabled="" type="checkbox" checked=""> Wiki &amp; 工程日志建立 ✅</p>
</li>
</ul>
<hr data-start="3146" data-end="3149">
<h2 data-start="3151" data-end="3173">🧭 下一步 / Next Steps</h2>
<p data-start="3175" data-end="3204">🔜 <strong data-start="3178" data-end="3204">Day 2 - Milvus 向量数据库集成</strong></p>
<ul data-start="3205" data-end="3283">
<li data-start="3205" data-end="3225">
<p data-start="3207" data-end="3225">在 Docker 启动 Milvus</p>
</li>
<li data-start="3226" data-end="3262">
<p data-start="3228" data-end="3262">使用 Python SDK 建立 collection schema</p>
</li>
<li data-start="3263" data-end="3283">
<p data-start="3265" data-end="3283">完成最小化 RAG Pipeline</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>