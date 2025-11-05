<html>
<body>
<!--StartFragment--><h4 data-start="1859" data-end="1869">🎯 目标</h4>
<p data-start="1870" data-end="1937">实现 <code data-start="1873" data-end="1889">libs/chunking/</code> 文本切分工具类，设计统一 API 契约，使 /ingest 接口能接受 dry-run 任务。</p>
<h4 data-start="1939" data-end="1950">✅ 完成内容</h4>
<ul data-start="1951" data-end="2352">
<li data-start="1951" data-end="2078">
<p data-start="1953" data-end="1975"><strong data-start="1953" data-end="1973">Chunking Library</strong></p>
<ul data-start="1978" data-end="2078">
<li data-start="1978" data-end="2009">
<p data-start="1980" data-end="2009">支持 <code data-start="1983" data-end="1989">char</code> / <code data-start="1992" data-end="2002">sentence</code> 两种策略</p>
</li>
<li data-start="2012" data-end="2039">
<p data-start="2014" data-end="2039">参数：<code data-start="2017" data-end="2023">size</code>、<code data-start="2024" data-end="2033">overlap</code> 可配置</p>
</li>
<li data-start="2042" data-end="2078">
<p data-start="2044" data-end="2078">输出 <code data-start="2047" data-end="2054">Chunk</code> 对象（含 id、text、span、meta）</p>
</li>
</ul>
</li>
<li data-start="2079" data-end="2204">
<p data-start="2081" data-end="2097"><strong data-start="2081" data-end="2095">Ingest API</strong></p>
<ul data-start="2100" data-end="2204">
<li data-start="2100" data-end="2135">
<p data-start="2102" data-end="2135">路由： <code data-start="2106" data-end="2133">POST /ingest?dry_run=true</code></p>
</li>
<li data-start="2138" data-end="2173">
<p data-start="2140" data-end="2173">功能： 仅校验并生成 task_id （不写入 Milvus）</p>
</li>
<li data-start="2176" data-end="2204">
<p data-start="2178" data-end="2204">返回： <code data-start="2182" data-end="2191">task_id</code> + 校验 payload</p>
</li>
</ul>
</li>
<li data-start="2205" data-end="2272">
<p data-start="2207" data-end="2218"><strong data-start="2207" data-end="2216">Tests</strong></p>
<ul data-start="2221" data-end="2272">
<li data-start="2221" data-end="2254">
<p data-start="2223" data-end="2254">六项 pytest 验证 chunk 逻辑、边界、参数错误</p>
</li>
<li data-start="2257" data-end="2272">
<p data-start="2259" data-end="2272">全部 passed ✅</p>
</li>
</ul>
</li>
<li data-start="2273" data-end="2352">
<p data-start="2275" data-end="2283"><strong data-start="2275" data-end="2281">配置</strong></p>
<ul data-start="2286" data-end="2352">
<li data-start="2286" data-end="2312">
<p data-start="2288" data-end="2312">新增 <code data-start="2291" data-end="2303">pytest.ini</code> （统一路径）</p>
</li>
<li data-start="2315" data-end="2352">
<p data-start="2317" data-end="2352">移除 <code data-start="2320" data-end="2339">tests/__init__.py</code> 避免 import 循环</p>
</li>
</ul>
</li>
</ul>
<h4 data-start="2354" data-end="2371">⚙️ 主要踩坑 &amp; 修复</h4>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
问题 | 根因 | 解决
-- | -- | --
pytest 找不到 libs | 没设置 PYTHONPATH | 添加 pytest.ini 并 pythonpath=.
pytest 卡死 | overlap 导致 死循环 | 增加 if next_i <= i: next_i = i+1 保护
tests 目录 | 有 __init__.py 触发循环导入 | 已删除

</div></div>
<h4 data-start="2599" data-end="2611">🧠 调试经验</h4>
<ul data-start="2612" data-end="2760">
<li data-start="2612" data-end="2667">
<p data-start="2614" data-end="2667">单测调试： <code data-start="2620" data-end="2667">pytest -v tests/test_chunking.py::&lt;case_name&gt;</code></p>
</li>
<li data-start="2668" data-end="2760">
<p data-start="2670" data-end="2760">导入验证： <code data-start="2676" data-end="2760">python -c "from libs.chunking.text_chunker import TextChunker; print(TextChunker)"</code></p>
</li>
</ul>
<h4 data-start="2762" data-end="2773">✅ 测试结果</h4>
<pre class="overflow-visible!" data-start="2774" data-end="2817"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>pytest -</span><span><span class="hljs-selector-tag">q</span></span><span>
......
</span><span><span class="hljs-number">6</span></span><span> passed in </span><span><span class="hljs-number">0.35</span></span><span> s</span></span></code></div></div></pre><!--EndFragment-->
</body>
</html>