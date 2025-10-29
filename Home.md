<html>
<body>
<!--StartFragment--><h2 data-start="80" data-end="117">🧠 RAG Milvus Enterprise - 项目 Wiki</h2>
<p data-start="119" data-end="194">欢迎来到项目知识库。本 Wiki 记录项目工程过程、系统设计、架构演进与每日开发日志。<br data-start="162" data-end="165">
✅ 目标是构建一个<strong data-start="174" data-end="190">企业级 RAG 检索系统</strong>，包含：</p>
<ul data-start="196" data-end="371">
<li data-start="196" data-end="210">
<p data-start="198" data-end="210">Milvus 向量数据库</p>
</li>
<li data-start="211" data-end="238">
<p data-start="213" data-end="238">文档嵌入 &amp; 检索增强（RAG Pipeline）</p>
</li>
<li data-start="239" data-end="252">
<p data-start="241" data-end="252">FastAPI 微服务</p>
</li>
<li data-start="253" data-end="274">
<p data-start="255" data-end="274">Docker + AWS ECS 部署</p>
</li>
<li data-start="275" data-end="298">
<p data-start="277" data-end="298">CI/CD（GitHub Actions）</p>
</li>
<li data-start="299" data-end="334">
<p data-start="301" data-end="334">Observability（Prometheus/Grafana）</p>
</li>
<li data-start="335" data-end="371">
<p data-start="337" data-end="371">Engineering Design + Best Practice</p>
</li>
</ul>
<hr data-start="373" data-end="376">
<h2 data-start="378" data-end="388">📚 开发日志</h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Day | 进度内容 | 状态
-- | -- | --
✅ Day 1 - 项目初始化 | 环境+仓库+FastAPI启动 | ✅ 完成
Day 2 - Milvus 接入 | 本地 Milvus + 集成 SDK | 🔜
Day 3 - Embedding Pipeline | OpenAI Embedding + 存入 Milvus | 🔜
Day 4 - Ingestion Service | 文档上传服务 | 🔜
Day 5 - Hybrid Search + Rerank | RRF/BM25 混合召回 | 🔜

</div></div>
<hr data-start="900" data-end="903">
<h2 data-start="905" data-end="917">📦 项目模块结构</h2>
<pre class="overflow-visible!" data-start="919" data-end="1070"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>services/         </span><span><span class="hljs-comment"># 业务服务层</span></span><span>
  api_gateway/    </span><span><span class="hljs-comment"># FastAPI REST API</span></span><span>
libs/             </span><span><span class="hljs-comment"># 公共逻辑库</span></span><span>
infra/            </span><span><span class="hljs-comment"># DevOps 资源</span></span><span>
tests/            </span><span><span class="hljs-comment"># 单元测试</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="1072" data-end="1075">
<h2 data-start="1077" data-end="1085">🧭 导航</h2>
<ul data-start="1086" data-end="1158">
<li data-start="1086" data-end="1120">
<p data-start="1088" data-end="1120">✅ <a data-start="1090" data-end="1120" class="decorated-link cursor-pointer" rel="noopener">Day 1 - 项目初始化<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
</li>
<li data-start="1121" data-end="1135">
<p data-start="1123" data-end="1135">Day 2 (即将发布)</p>
</li>
<li data-start="1136" data-end="1147">
<p data-start="1138" data-end="1147">架构设计图（待建）</p>
</li>
<li data-start="1148" data-end="1158">
<p data-start="1150" data-end="1158">部署文档（待建）</p>
</li>
</ul>
<!--EndFragment-->
</body>
</html>
