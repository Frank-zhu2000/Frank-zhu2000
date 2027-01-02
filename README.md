<div align="center">
  <a href="https://github.com/Frank-zhu2000">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
      <img src="./assets/banner-light.svg" alt="Frank Zhu — AI / LLM & Agent Harness Engineer" width="100%" />
    </picture>
  </a>

  <p align="center">
    <a href="https://github.com/Frank-zhu2000">
      <img src="https://img.shields.io/badge/GitHub-Frank--zhu2000-0f172a?style=flat-square&logo=github" alt="GitHub" />
    </a>
    <img src="https://img.shields.io/badge/Focus-AI%20Agent%20%7C%20LLM%20%7C%20RAG-0284c7?style=flat-square" alt="Focus" />
    <!-- OSS_BADGE:START --><img src="https://img.shields.io/badge/OSS%20PRs-64%20Merged%20%C2%B7%20952k%2B%E2%98%85-0ea5e9?style=flat-square&logo=github" alt="OSS PRs" /><!-- OSS_BADGE:END -->
    <img src="https://img.shields.io/badge/Location-Shanghai-4f46e5?style=flat-square" alt="Location" />
    <img src="https://komarev.com/ghpvc/?username=Frank-zhu2000&label=Views&color=0284c7&style=flat-square" alt="Profile Views" />
  </p>
</div>

---

### 👨‍💻 关于我 · About Me

- 🔭 **专注方向**：AI 工程师 / 大模型算法工程师，深耕 **AI Agent**、**Agent Harness**、**RAG 管线**与全栈工程化落地。
- 🎓 **学术背景**：电子工程（EE）专业**硕士研究生**，研究方向涵盖 **人工智能、CV、NLP 与多模态（Multimodal）**，具备多项算法项目实战、算法竞赛与学术论文研究经历。
- 🧠 **技术聚焦**：专注于工具调用（Tool Use / MCP）、上下文与记忆管理、多 Agent 协作编排、混合检索与系统级评测。
- 🤝 **开源贡献**：持续向 **腾讯、阿里、清华、港大** 等头部企业与高校实验室开源项目贡献核心修复与工程改进，累计 <!-- ABOUT_OSS_STAT:START -->**64 个已合并 PR · 18 个仓库 · 952k+ Stars 生态**<!-- ABOUT_OSS_STAT:END -->。<br /><!-- ORG_BADGES:START --><img src="https://img.shields.io/badge/Tencent%20%E8%85%BE%E8%AE%AF-9%20PRs-1e293b?style=flat-square&labelColor=0052D9" alt="Tencent 腾讯" /> <img src="https://img.shields.io/badge/Alibaba%20%E9%98%BF%E9%87%8C-9%20PRs-1e293b?style=flat-square&labelColor=FF6A00&logo=alibabadotcom&logoColor=white" alt="Alibaba 阿里" /> <img src="https://img.shields.io/badge/Tsinghua%20%E6%B8%85%E5%8D%8E-16%20PRs-1e293b?style=flat-square&labelColor=660874" alt="Tsinghua 清华" /> <img src="https://img.shields.io/badge/HKU%20%E6%B8%AF%E5%A4%A7-7%20PRs-1e293b?style=flat-square&labelColor=006B54" alt="HKU 港大" /><!-- ORG_BADGES:END -->
- 📫 **交流协作**：欢迎就 Agent 架构、Harness 工程与大模型生产化落地展开交流，也欢迎通过 Issue / PR 联系！

---

### 🏆 核心项目 · Featured Projects

<table width="100%">
  <tr>
    <td colspan="2" valign="top">
      <h4>🧠 <a href="https://github.com/Frank-zhu2000/memohub">memohub</a></h4>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/Agent%20Memory-0284c7?style=flat-square" alt="Agent Memory" />
        <img src="https://img.shields.io/badge/MCP%20%2B%20PG16%20RLS-6366f1?style=flat-square" alt="MCP + PG16 RLS" />
        <img src="https://img.shields.io/badge/Eval%20192%2F192-059669?style=flat-square" alt="Eval 192/192" />
      </p>
      <p>面向个人日常、团队协作与企业 Agent Infra 的<strong>轻量化可治理开源记忆中台</strong>，以「同核双模 + 1 厚内核 4 薄壳」打通多端 Agent 长期记忆、权限隔离与合规治理。</p>
      <ul>
        <li><strong>同核双模与认知召回</strong>：单机 SQLite + <code>sqlite-vec</code> 零外置依赖，切环境变量直连 PG16 + <code>pgvector</code>；支持双时间轴 <code>as_of</code> 回放、中文 BM25 + 向量 RRF、轻图多跳与 Reflect 问答</li>
        <li><strong>企业级隔离与合规证明</strong>：四档 ACL SQL 下推 + PG16 25 表 <code>FORCE RLS</code>，KMS 信封加密冷归档与防篡改签名擦除证书，双语离线评测 <strong>Q1–Q24 192/192 通过 · 零越权 · 零残留</strong>（混合召回 P95 5.084 ms）</li>
        <li><strong>多端薄壳与工程化交付</strong>：原生兼容 Claude Code / Cursor / Codex / OpenCode / MCP（15 工具）与零代码 LLM Proxy，内置零构建 <code>/console</code> 治理台与生产级 Helm Chart</li>
      </ul>
      <p>
        <a href="https://frank-zhu2000.github.io/memohub/">🌐 <b>在线展示页</b></a> ·
        <a href="https://frank-zhu2000.github.io/memohub/diagrams/memohub-architecture.html">🗺️ <b>交互架构图</b></a> ·
        <a href="https://github.com/Frank-zhu2000/memohub">📦 <b>查看仓库</b></a> ·
        <a href="https://github.com/Frank-zhu2000/memohub/blob/v1.2.0/docs/reports/v1.2-eval-and-release-report.md">📊 <b>v1.2.0 验收报告</b></a>
      </p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h4>📘 <a href="https://github.com/Frank-zhu2000/repo-mastery-html">repo-mastery-html</a></h4>
      <p>
        <img src="https://img.shields.io/badge/JavaScript-0ea5e9?style=flat-square&logo=javascript&logoColor=white" alt="JavaScript" />
        <img src="https://img.shields.io/badge/Agent%20Skill-6366f1?style=flat-square" alt="Agent Skill" />
        <img src="https://img.shields.io/badge/Zero%20Deps-059669?style=flat-square" alt="Zero Deps" />
      </p>
      <p>把任意 GitHub 开源仓库一键转化为<strong>「0 基础到精通」离线单文件 HTML 互动学习系统</strong>，让源码拆解即开即学。</p>
      <ul>
        <li><strong>三大交互蓝图</strong>：全链路数据流、技术架构边界与业务泳道图联动定位</li>
        <li><strong>沉浸学习工坊</strong>：痛点类比 + I/O 真实数据契约 + <strong>100% 逐行中文源码精注</strong></li>
        <li><strong>工程化验收</strong>：单文件零依赖输出 · Headless CDP 零溢出自动校验</li>
      </ul>
      <p>
        <a href="https://frank-zhu2000.github.io/repo-mastery-html/">🌐 <b>在线 Demo (WeKnora)</b></a> ·
        <a href="https://github.com/Frank-zhu2000/repo-mastery-html">📦 <b>查看仓库</b></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h4>⚡ <a href="https://github.com/Frank-zhu2000/ragforge">ragforge</a></h4>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/BM25%20%2B%20RRF-0284c7?style=flat-square" alt="BM25 + RRF" />
        <img src="https://img.shields.io/badge/RAG%20Eval-059669?style=flat-square" alt="RAG Eval" />
      </p>
      <p>轻量、高性能且模块化的 Python <strong>RAG 数据管线工具包</strong>，聚焦可复现的语义分块、混合检索与量化评测。</p>
      <ul>
        <li><strong>零臃肿核心</strong>：仅依赖 Python 标准库，无重型框架锁定、极速启动</li>
        <li><strong>上下文感知分块</strong>：支持 Markdown 标题面包屑与代码函数/类边界切分</li>
        <li><strong>混合检索与评测</strong>：Okapi BM25 + 向量 RRF 融合 · Hit Rate / MRR / NDCG / Faithfulness + CLI</li>
      </ul>
      <p>
        <a href="https://github.com/Frank-zhu2000/ragforge">📦 <b>查看仓库</b></a> ·
        <a href="https://github.com/Frank-zhu2000/ragforge#readme">📖 <b>文档与架构</b></a>
      </p>
    </td>
  </tr>
</table>

---

### 🤝 开源贡献 · Open Source Contributions

<!-- CONTRIBUTIONS:START -->
> 累计向 **腾讯（Tencent）**、**阿里（Alibaba / AgentScope）**、**清华大学（THU-MAIC）**、**香港大学（HKUDS）** 等知名企业、高校实验室与高星开源社区贡献 **64** 个已合并 PR，覆盖 **18** 个开源项目，上游生态累计 **952k+ Stars** · 每日由 GitHub Actions 自动同步。

| 仓库 | ⭐ Stars | 已合并 PR | 代表 PR |
| :--- | :---: | :---: | :--- |
| <img src="https://github.com/affaan-m.png?size=40" width="18" height="18" align="absmiddle" alt="affaan-m" /> [affaan-m/ECC](https://github.com/affaan-m/ECC) | 333.3k | 2 | [#3157 fix(gateguard): ignore heredoc prose for tee and path-qualified sinks](https://github.com/affaan-m/ECC/pull/3157) |
| <img src="https://github.com/bytedance.png?size=40" width="18" height="18" align="absmiddle" alt="bytedance" /> [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | 88.7k | 1 | [#8814 fix(frontend): use finished in subagent batch progress copy](https://github.com/bytedance/deer-flow/pull/8814) |
| <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | 70.3k | 5 | [#4248 fix(reading): preserve PDF highlights across page boundaries](https://github.com/HKUDS/DeepTutor/pull/4248) |
| <img src="https://github.com/alibaba.png?size=40" width="18" height="18" align="absmiddle" alt="alibaba" /> [alibaba/open-code-review](https://github.com/alibaba/open-code-review) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 62.5k | 5 | [#1757 fix(viewer): show a live review as running instead of aborted](https://github.com/alibaba/open-code-review/pull/1757) |
| <img src="https://github.com/JustVugg.png?size=40" width="18" height="18" align="absmiddle" alt="JustVugg" /> [JustVugg/colibri](https://github.com/JustVugg/colibri) | 58.2k | 3 | [#1622 fix(v4): use direct reads for per_matrix REAP expert records](https://github.com/JustVugg/colibri/pull/1622) |
| <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/nanobot](https://github.com/HKUDS/nanobot) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | 51.2k | 1 | [#5873 refactor(utils): dedupe atomic JSONL write helper](https://github.com/HKUDS/nanobot/pull/5873) |
| <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | 49.9k | 16 | [#2016 fix(export): keep long PPTX formulas on one line](https://github.com/THU-MAIC/OpenMAIC/pull/2016) |
| <img src="https://github.com/zhayujie.png?size=40" width="18" height="18" align="absmiddle" alt="zhayujie" /> [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48.7k | 3 | [#3680 docs: document COW_DATA_DIR and cow-data volume for Docker upgrades](https://github.com/zhayujie/CowAgent/pull/3680) |
| <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | 45.2k | 1 | [#1812 fix(futu): stop profiles from pinning the HK trade market](https://github.com/HKUDS/Vibe-Trading/pull/1812) |
| <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/WeKnora](https://github.com/Tencent/WeKnora) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | 40.8k | 7 | [#4719 fix(chat): keep distinct facts in partial-overlap dedup](https://github.com/Tencent/WeKnora/pull/4719) |
| <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 38.9k | 4 | [#8992 fix(mcp): disambiguate colliding exposed tool names](https://github.com/agentscope-ai/QwenPaw/pull/8992) |
| <img src="https://github.com/1Panel-dev.png?size=40" width="18" height="18" align="absmiddle" alt="1Panel-dev" /> [1Panel-dev/MaxKB](https://github.com/1Panel-dev/MaxKB) | 23.8k | 1 | [#7086 fix: MCP node should not mark all params required when schema has no required](https://github.com/1Panel-dev/MaxKB/pull/7086) |
| <img src="https://github.com/EverMind-AI.png?size=40" width="18" height="18" align="absmiddle" alt="EverMind-AI" /> [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) | 14.3k | 1 | [#657 fix(tokenizer): keep Hangul tokens with character bigrams](https://github.com/EverMind-AI/EverOS/pull/657) |
| <img src="https://github.com/vastsa.png?size=40" width="18" height="18" align="absmiddle" alt="vastsa" /> [vastsa/PI-Desktop](https://github.com/vastsa/PI-Desktop) | 8.9k | 5 | [#1764 fix(agent-runtime): discover native sessions in configured sessionDir](https://github.com/vastsa/PI-Desktop/pull/1764) |
| <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/teamai-cli](https://github.com/Tencent/teamai-cli) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | 6.1k | 2 | [#1042 feat: add teamai.yaml language for English agent texts (#1014)](https://github.com/Tencent/teamai-cli/pull/1042) |
| <img src="https://github.com/melgarafael.png?size=40" width="18" height="18" align="absmiddle" alt="melgarafael" /> [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) | 5.9k | 2 | [#2781 fix(ia): preço do Gemini 3.6/3.7/3.8 Flash dobra em 2027-01-01 (#2563)](https://github.com/melgarafael/DeskcommCRM/pull/2781) |
| <img src="https://github.com/spacering-net.png?size=40" width="18" height="18" align="absmiddle" alt="spacering-net" /> [spacering-net/codeg](https://github.com/spacering-net/codeg) | 5.1k | 4 | [#945 fix(work-task): fail an empty end_turn that reported an agent error](https://github.com/spacering-net/codeg/pull/945) |
| <img src="https://github.com/techflag.png?size=40" width="18" height="18" align="absmiddle" alt="techflag" /> [techflag/workdsh](https://github.com/techflag/workdsh) | 387 | 1 | [#68 fix(experts): share one agents home for publish and execution](https://github.com/techflag/workdsh/pull/68) |

<details>
<summary>📂 展开查看全部已合并 PR 完整明细（39 条实时记录 + 12 条历史归档代表记录）</summary>

#### 近期实时已合并 PR（39 条）

| 合并日期 | 仓库 | PR |
| :---: | :--- | :--- |
| 2027-01-01 | <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | [#4248 fix(reading): preserve PDF highlights across page boundaries](https://github.com/HKUDS/DeepTutor/pull/4248) |
| 2027-01-01 | <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | [#4231 fix(reading): keep PDF highlights out of column gutters](https://github.com/HKUDS/DeepTutor/pull/4231) |
| 2027-01-01 | <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | [#4032 ci: migrate test workflow actions to Node 24 runtime](https://github.com/HKUDS/DeepTutor/pull/4032) |
| 2026-12-09 | <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | [#8992 fix(mcp): disambiguate colliding exposed tool names](https://github.com/agentscope-ai/QwenPaw/pull/8992) |
| 2026-12-07 | <img src="https://github.com/EverMind-AI.png?size=40" width="18" height="18" align="absmiddle" alt="EverMind-AI" /> [EverMind-AI/EverOS](https://github.com/EverMind-AI/EverOS) | [#657 fix(tokenizer): keep Hangul tokens with character bigrams](https://github.com/EverMind-AI/EverOS/pull/657) |
| 2026-12-01 | <img src="https://github.com/alibaba.png?size=40" width="18" height="18" align="absmiddle" alt="alibaba" /> [alibaba/open-code-review](https://github.com/alibaba/open-code-review) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | [#1757 fix(viewer): show a live review as running instead of aborted](https://github.com/alibaba/open-code-review/pull/1757) |
| 2026-11-30 | <img src="https://github.com/bytedance.png?size=40" width="18" height="18" align="absmiddle" alt="bytedance" /> [bytedance/deer-flow](https://github.com/bytedance/deer-flow) | [#8814 fix(frontend): use finished in subagent batch progress copy](https://github.com/bytedance/deer-flow/pull/8814) |
| 2026-11-13 | <img src="https://github.com/alibaba.png?size=40" width="18" height="18" align="absmiddle" alt="alibaba" /> [alibaba/open-code-review](https://github.com/alibaba/open-code-review) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | [#1766 fix(action): show warnings in zero-finding PR summaries](https://github.com/alibaba/open-code-review/pull/1766) |
| 2026-11-03 | <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | [#8514 fix(desktop): bundle visual_compression glyph atlas assets](https://github.com/agentscope-ai/QwenPaw/pull/8514) |
| 2026-11-03 | <img src="https://github.com/alibaba.png?size=40" width="18" height="18" align="absmiddle" alt="alibaba" /> [alibaba/open-code-review](https://github.com/alibaba/open-code-review) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | [#1837 fix(diff): keep tracked gitignored files in workspace review](https://github.com/alibaba/open-code-review/pull/1837) |
| 2026-10-31 | <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | [#2127 fix(web): keep the composer resources popover inside the viewport](https://github.com/HKUDS/DeepTutor/pull/2127) |
| 2026-10-30 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#2016 fix(export): keep long PPTX formulas on one line](https://github.com/THU-MAIC/OpenMAIC/pull/2016) |
| 2026-10-28 | <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | [#8438 fix(mail): do not append domain when account name is already a full address](https://github.com/agentscope-ai/QwenPaw/pull/8438) |
| 2026-10-28 | <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | [#2121 fix(web): follow the OS theme by default and add a System option](https://github.com/HKUDS/DeepTutor/pull/2121) |
| 2026-10-28 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#2061 fix(workbench): delete one character of a partial skill handle](https://github.com/THU-MAIC/OpenMAIC/pull/2061) |
| 2026-10-28 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#2022 fix(models): resolve Ark Agent Plan model metadata through catalog aliases](https://github.com/THU-MAIC/OpenMAIC/pull/2022) |
| 2026-10-28 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#2021 fix(narration): keep Greek letters like π as symbols in captions](https://github.com/THU-MAIC/OpenMAIC/pull/2021) |
| 2026-10-28 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#2018 fix(editor): keep inline formulas when legacy canvas text is edited](https://github.com/THU-MAIC/OpenMAIC/pull/2018) |
| 2026-10-27 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#2027 fix(agent-runtime): keep the system prompt stable when materials change (AI-assisted)](https://github.com/THU-MAIC/OpenMAIC/pull/2027) |
| 2026-10-26 | <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | [#8362 fix(console): scope chat input drafts to the conversation](https://github.com/agentscope-ai/QwenPaw/pull/8362) |
| 2026-10-26 | <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/WeKnora](https://github.com/Tencent/WeKnora) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | [#4719 fix(chat): keep distinct facts in partial-overlap dedup](https://github.com/Tencent/WeKnora/pull/4719) |
| 2026-10-26 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#1983 fix(agent): cap parallel generate_tts calls and keep failure reasons](https://github.com/THU-MAIC/OpenMAIC/pull/1983) |
| 2026-10-23 | <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/WeKnora](https://github.com/Tencent/WeKnora) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | [#4573 fix(docparser): treat anydoc resource limits as permanent parse failures](https://github.com/Tencent/WeKnora/pull/4573) |
| 2026-10-21 | <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/WeKnora](https://github.com/Tencent/WeKnora) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | [#4561 fix(db): stop logging bound parameters in GORM slow-query logs](https://github.com/Tencent/WeKnora/pull/4561) |
| 2026-10-20 | <img src="https://github.com/vastsa.png?size=40" width="18" height="18" align="absmiddle" alt="vastsa" /> [vastsa/PI-Desktop](https://github.com/vastsa/PI-Desktop) | [#1764 fix(agent-runtime): discover native sessions in configured sessionDir](https://github.com/vastsa/PI-Desktop/pull/1764) |
| 2026-10-19 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#1908 fix(agents): match generated agent voices to catalogue gender (#1084)](https://github.com/THU-MAIC/OpenMAIC/pull/1908) |
| 2026-10-19 | <img src="https://github.com/vastsa.png?size=40" width="18" height="18" align="absmiddle" alt="vastsa" /> [vastsa/PI-Desktop](https://github.com/vastsa/PI-Desktop) | [#1739 fix(plugins): allow relative paths inside a drive-root workspace](https://github.com/vastsa/PI-Desktop/pull/1739) |
| 2026-10-19 | <img src="https://github.com/alibaba.png?size=40" width="18" height="18" align="absmiddle" alt="alibaba" /> [alibaba/open-code-review](https://github.com/alibaba/open-code-review) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | [#1721 docs(contributing): refresh Project Structure tree (#1441)](https://github.com/alibaba/open-code-review/pull/1721) |
| 2026-10-18 | <img src="https://github.com/techflag.png?size=40" width="18" height="18" align="absmiddle" alt="techflag" /> [techflag/workdsh](https://github.com/techflag/workdsh) | [#68 fix(experts): share one agents home for publish and execution](https://github.com/techflag/workdsh/pull/68) |
| 2026-10-17 | <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/WeKnora](https://github.com/Tencent/WeKnora) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | [#4432 fix(agent): share one configurable budget for web_fetch](https://github.com/Tencent/WeKnora/pull/4432) |
| 2026-10-14 | <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | [#1893 fix(pi): reject null storeState.scenes members with 400 (#1821)](https://github.com/THU-MAIC/OpenMAIC/pull/1893) |
| 2026-10-14 | <img src="https://github.com/spacering-net.png?size=40" width="18" height="18" align="absmiddle" alt="spacering-net" /> [spacering-net/codeg](https://github.com/spacering-net/codeg) | [#945 fix(work-task): fail an empty end_turn that reported an agent error](https://github.com/spacering-net/codeg/pull/945) |
| 2026-10-13 | <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/WeKnora](https://github.com/Tencent/WeKnora) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | [#4208 fix(docs): prebundle fastdom when mermaid imports it (#2899)](https://github.com/Tencent/WeKnora/pull/4208) |
| 2026-10-13 | <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | [#1812 fix(futu): stop profiles from pinning the HK trade market](https://github.com/HKUDS/Vibe-Trading/pull/1812) |
| 2026-10-13 | <img src="https://github.com/spacering-net.png?size=40" width="18" height="18" align="absmiddle" alt="spacering-net" /> [spacering-net/codeg](https://github.com/spacering-net/codeg) | [#926 fix(acp): stop empty check_user_feedback calls from looping](https://github.com/spacering-net/codeg/pull/926) |
| 2026-10-12 | <img src="https://github.com/zhayujie.png?size=40" width="18" height="18" align="absmiddle" alt="zhayujie" /> [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | [#3680 docs: document COW_DATA_DIR and cow-data volume for Docker upgrades](https://github.com/zhayujie/CowAgent/pull/3680) |
| 2026-10-12 | <img src="https://github.com/melgarafael.png?size=40" width="18" height="18" align="absmiddle" alt="melgarafael" /> [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) | [#2781 fix(ia): preço do Gemini 3.6/3.7/3.8 Flash dobra em 2027-01-01 (#2563)](https://github.com/melgarafael/DeskcommCRM/pull/2781) |
| 2026-10-12 | <img src="https://github.com/vastsa.png?size=40" width="18" height="18" align="absmiddle" alt="vastsa" /> [vastsa/PI-Desktop](https://github.com/vastsa/PI-Desktop) | [#1577 fix(asktool): scroll long question prompts inside the card (#1531)](https://github.com/vastsa/PI-Desktop/pull/1577) |
| 2026-10-12 | <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/teamai-cli](https://github.com/Tencent/teamai-cli) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | [#1042 feat: add teamai.yaml language for English agent texts (#1014)](https://github.com/Tencent/teamai-cli/pull/1042) |

#### 早期历史归档代表记录（25 PR · 12 仓库）

| 仓库 | ⭐ Stars | 历史合并数 | 代表 PR |
| :--- | :---: | :---: | :--- |
| <img src="https://github.com/affaan-m.png?size=40" width="18" height="18" align="absmiddle" alt="affaan-m" /> [affaan-m/ECC](https://github.com/affaan-m/ECC) | 333.3k | 2 | [#3157 fix(gateguard): ignore heredoc prose for tee and path-qualified sinks](https://github.com/affaan-m/ECC/pull/3157) |
| <img src="https://github.com/alibaba.png?size=40" width="18" height="18" align="absmiddle" alt="alibaba" /> [alibaba/open-code-review](https://github.com/alibaba/open-code-review) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 62.5k | 1 | [#1449 docs(assurance): correct API key storage claims](https://github.com/alibaba/open-code-review/pull/1449) |
| <img src="https://github.com/JustVugg.png?size=40" width="18" height="18" align="absmiddle" alt="JustVugg" /> [JustVugg/colibri](https://github.com/JustVugg/colibri) | 58.2k | 3 | [#1622 fix(v4): use direct reads for per_matrix REAP expert records](https://github.com/JustVugg/colibri/pull/1622) |
| <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/nanobot](https://github.com/HKUDS/nanobot) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | 51.2k | 1 | [#5873 refactor(utils): dedupe atomic JSONL write helper](https://github.com/HKUDS/nanobot/pull/5873) |
| <img src="https://github.com/THU-MAIC.png?size=40" width="18" height="18" align="absmiddle" alt="THU-MAIC" /> [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) <img src="https://img.shields.io/badge/%E6%B8%85%E5%8D%8E-660874?style=flat-square" height="16" align="absmiddle" alt="清华" /> | 49.9k | 7 | [#1651 fix(generation): reject invalid quiz option shapes and constrain values at the source](https://github.com/THU-MAIC/OpenMAIC/pull/1651) |
| <img src="https://github.com/zhayujie.png?size=40" width="18" height="18" align="absmiddle" alt="zhayujie" /> [zhayujie/CowAgent](https://github.com/zhayujie/CowAgent) | 48.7k | 2 | [#3199 fix: check token budget before turn-count trim](https://github.com/zhayujie/CowAgent/pull/3199) |
| <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/WeKnora](https://github.com/Tencent/WeKnora) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | 40.8k | 2 | [#3531 docs(ollama): document embedding model config and RAM guidance](https://github.com/Tencent/WeKnora/pull/3531) |
| <img src="https://github.com/1Panel-dev.png?size=40" width="18" height="18" align="absmiddle" alt="1Panel-dev" /> [1Panel-dev/MaxKB](https://github.com/1Panel-dev/MaxKB) | 23.8k | 1 | [#7086 fix: MCP node should not mark all params required when schema has no required](https://github.com/1Panel-dev/MaxKB/pull/7086) |
| <img src="https://github.com/vastsa.png?size=40" width="18" height="18" align="absmiddle" alt="vastsa" /> [vastsa/PI-Desktop](https://github.com/vastsa/PI-Desktop) | 8.9k | 2 | [#632 fix(host-core): detect MSIX Store pwsh app-execution aliases](https://github.com/vastsa/PI-Desktop/pull/632) |
| <img src="https://github.com/Tencent.png?size=40" width="18" height="18" align="absmiddle" alt="Tencent" /> [Tencent/teamai-cli](https://github.com/Tencent/teamai-cli) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | 6.1k | 1 | [#626 docs: fix CONTRIBUTING branch baseline and dogfood setup](https://github.com/Tencent/teamai-cli/pull/626) |
| <img src="https://github.com/melgarafael.png?size=40" width="18" height="18" align="absmiddle" alt="melgarafael" /> [melgarafael/DeskcommCRM](https://github.com/melgarafael/DeskcommCRM) | 5.9k | 1 | [#1288 fix(migrations): align MANIFEST timestamp for 0238 with filename](https://github.com/melgarafael/DeskcommCRM/pull/1288) |
| <img src="https://github.com/spacering-net.png?size=40" width="18" height="18" align="absmiddle" alt="spacering-net" /> [spacering-net/codeg](https://github.com/spacering-net/codeg) | 5.1k | 2 | [#778 fix(acp): update session transcript pointer after /clear](https://github.com/spacering-net/codeg/pull/778) |

</details>

<details>
<summary>🔄 展开查看评审中 Open PR（18 条 · 覆盖 11 个仓库，合入后自动晋升至主表）</summary>

| 仓库 | ⭐ Stars | 提交日期 | PR |
| :--- | :---: | :---: | :--- |
| <img src="https://github.com/NousResearch.png?size=40" width="18" height="18" align="absmiddle" alt="NousResearch" /> [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | 278.9k | 2026-10-18 | [#140813 fix(agent): accept reasoning effort max on Muse Spark 1.3](https://github.com/NousResearch/hermes-agent/pull/140813) |
| <img src="https://github.com/langgenius.png?size=40" width="18" height="18" align="absmiddle" alt="langgenius" /> [langgenius/dify](https://github.com/langgenius/dify) | 164.1k | 2026-10-28 | [#44927 fix(api): keep saved answer when provider last_used update fails](https://github.com/langgenius/dify/pull/44927) |
| <img src="https://github.com/google-gemini.png?size=40" width="18" height="18" align="absmiddle" alt="google-gemini" /> [google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) | 110.5k | 2026-12-30 | [#31180 fix(core): share inline MCP connections during subagent initialization](https://github.com/google-gemini/gemini-cli/pull/31180) |
| <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | 76.7k | 2026-10-17 | [#580 fix(freecad): correct primitive center-of-mass](https://github.com/HKUDS/CLI-Anything/pull/580) |
| <img src="https://github.com/alibaba.png?size=40" width="18" height="18" align="absmiddle" alt="alibaba" /> [alibaba/open-code-review](https://github.com/alibaba/open-code-review) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 62.5k | 2026-12-26 | [#2480 fix(config): preserve untouched JSON values when saving settings](https://github.com/alibaba/open-code-review/pull/2480) |
| <img src="https://github.com/HKUDS.png?size=40" width="18" height="18" align="absmiddle" alt="HKUDS" /> [HKUDS/nanobot](https://github.com/HKUDS/nanobot) <img src="https://img.shields.io/badge/%E6%B8%AF%E5%A4%A7-006B54?style=flat-square" height="16" align="absmiddle" alt="港大" /> | 51.2k | 2026-10-11 | [#6163 fix(channels): deliver provider retry waits through an opt-in hook](https://github.com/HKUDS/nanobot/pull/6163) |
| <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 38.9k | 2026-11-30 | [#8995 fix(install): bound the silent PyPI connectivity check](https://github.com/agentscope-ai/QwenPaw/pull/8995) |
| <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 38.9k | 2026-10-27 | [#8445 fix(mcp): support explicit legacy Streamable HTTP mode](https://github.com/agentscope-ai/QwenPaw/pull/8445) |
| <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 38.9k | 2026-10-22 | [#8389 fix(app): read QWENPAW_CORS_ORIGINS at runtime](https://github.com/agentscope-ai/QwenPaw/pull/8389) |
| <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/QwenPaw](https://github.com/agentscope-ai/QwenPaw) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 38.9k | 2026-10-22 | [#8384 fix(hub): reach Docker runtimes when the Hub runs in a container](https://github.com/agentscope-ai/QwenPaw/pull/8384) |
| <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 38.2k | 2026-12-29 | [#5268 fix(message): align Base64 replay with live tool output](https://github.com/agentscope-ai/agentscope/pull/5268) |
| <img src="https://github.com/agentscope-ai.png?size=40" width="18" height="18" align="absmiddle" alt="agentscope-ai" /> [agentscope-ai/agentscope](https://github.com/agentscope-ai/agentscope) <img src="https://img.shields.io/badge/%E9%98%BF%E9%87%8C-FF6A00?style=flat-square" height="16" align="absmiddle" alt="阿里" /> | 38.2k | 2026-10-28 | [#3539 fix(tool): stop reusing deleted task ids](https://github.com/agentscope-ai/agentscope/pull/3539) |
| <img src="https://github.com/TencentCloud.png?size=40" width="18" height="18" align="absmiddle" alt="TencentCloud" /> [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | 31.8k | 2026-10-20 | [#1748 fix(memory-core): restore per-agent agentId in the OpenClaw plugin](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1748) |
| <img src="https://github.com/TencentCloud.png?size=40" width="18" height="18" align="absmiddle" alt="TencentCloud" /> [TencentCloud/TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory) <img src="https://img.shields.io/badge/%E8%85%BE%E8%AE%AF-0052D9?style=flat-square" height="16" align="absmiddle" alt="腾讯" /> | 31.8k | 2026-10-16 | [#1669 fix(deploy): preserve memory-core gateway config across restarts](https://github.com/TencentCloud/TencentDB-Agent-Memory/pull/1669) |
| <img src="https://github.com/spacering-net.png?size=40" width="18" height="18" align="absmiddle" alt="spacering-net" /> [spacering-net/codeg](https://github.com/spacering-net/codeg) | 5.1k | 2026-10-12 | [#932 fix(delegation): replay the stored task and reopen a custom session with no agent turn](https://github.com/spacering-net/codeg/pull/932) |
| <img src="https://github.com/spacering-net.png?size=40" width="18" height="18" align="absmiddle" alt="spacering-net" /> [spacering-net/codeg](https://github.com/spacering-net/codeg) | 5.1k | 2026-10-11 | [#922 fix(appearance): apply the editor monospace font to conversation code blocks](https://github.com/spacering-net/codeg/pull/922) |
| <img src="https://github.com/spacering-net.png?size=40" width="18" height="18" align="absmiddle" alt="spacering-net" /> [spacering-net/codeg](https://github.com/spacering-net/codeg) | 5.1k | 2026-10-11 | [#920 fix(acp): drop an inherited CODEX_PATH so Codex uses its bundled CLI](https://github.com/spacering-net/codeg/pull/920) |
| <img src="https://github.com/matrixorigin.png?size=40" width="18" height="18" align="absmiddle" alt="matrixorigin" /> [matrixorigin/Astra](https://github.com/matrixorigin/Astra) | 40 | 2027-01-01 | [#1966 fix(cli): distinguish missing root durations in journal digest](https://github.com/matrixorigin/Astra/pull/1966) |

</details>
<!-- CONTRIBUTIONS:END -->

---

### 🛠️ 技术栈 · Tech Stack

| 领域 | 核心技术与工具 |
| :--- | :--- |
| **AI / LLM & Agent** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch" /> <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" /> <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangChain" /> <img src="https://img.shields.io/badge/LangGraph-14532D?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" /> <img src="https://img.shields.io/badge/DeepAgents-1E293B?style=flat-square" alt="DeepAgents" /> <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square" alt="OpenAI" /> <img src="https://img.shields.io/badge/vLLM-0F172A?style=flat-square" alt="vLLM" /> <img src="https://img.shields.io/badge/MCP-0EA5E9?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="MCP" /> <img src="https://img.shields.io/badge/Agent%20Skills-6366F1?style=flat-square" alt="Agent Skills" /> |
| **Full-Stack & Systems** | <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go" /> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" /> <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React" /> <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> |
| **Infra & Engineering** | <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" /> <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis" /> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux" /> <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" /> <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" /> |

---

### 📊 活跃度与提交热力 · Activity & Stats

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Frank-zhu2000/Frank-zhu2000/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Frank-zhu2000/Frank-zhu2000/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/Frank-zhu2000/Frank-zhu2000/output/github-contribution-grid-snake.svg" alt="GitHub Contribution Snake" width="100%" />
  </picture>

  <br />

  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=Frank-zhu2000&hide_border=true&background=0D1117&ring=38BDF8&fire=38BDF8&currStreakLabel=38BDF8&sideLabels=CBD5E1&currStreakNum=F1F5F9&sideNums=E2E8F0&dates=94A3B8&stroke=1E3154" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-streak-stats.herokuapp.com/?user=Frank-zhu2000&hide_border=true&background=FFFFFF&ring=0284C7&fire=0284C7&currStreakLabel=0284C7&sideLabels=334155&currStreakNum=0F172A&sideNums=1E293B&dates=64748B&stroke=DCE4F0" />
    <img src="https://github-readme-streak-stats.herokuapp.com/?user=Frank-zhu2000&hide_border=true&background=FFFFFF&ring=0284C7&fire=0284C7&currStreakLabel=0284C7&sideLabels=334155&currStreakNum=0F172A&sideNums=1E293B&dates=64748B&stroke=DCE4F0" alt="GitHub Streak Stats" width="72%" />
  </picture>
</div>

---

<p align="center">
  <sub>Build clean, reproducible AI systems · <a href="https://github.com/Frank-zhu2000">github.com/Frank-zhu2000</a></sub>
</p>
