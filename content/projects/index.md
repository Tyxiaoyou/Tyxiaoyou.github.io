---
title: "Projects"
date: 2026-06-27T00:40:00+08:00
draft: false
description: "A maintained collection of my public tools, Codex skills, and small utilities."
ShowReadingTime: false
---

{{< rawhtml >}}
<section class="project-collection" aria-label="Project collection">
  <article class="project-card project-card-featured">
    <div class="project-card__topline">
      <span class="project-card__status">Codex Skill</span>
      <span class="project-card__language">Python</span>
    </div>
    <h2>paper-writing-skill</h2>
    <p>
      面向学术论文写作的 Codex Skill：从一组 PDF 论文中学习可审计的 venue 写作 profile，
      再把这个 profile 变成可复用的论文写作子 Skill。
    </p>
    <ul>
      <li>构建论文语料 manifest，并抽取 PDF 文本。</li>
      <li>沉淀 venue-specific 的风格、修辞动作和质量检查规则。</li>
      <li>辅助 LaTeX 论文段落的起草、润色、重组和修订。</li>
    </ul>
    <div class="project-card__links">
      <a href="https://github.com/Tyxiaoyou/paper-writing-skill">GitHub</a>
    </div>
  </article>

  <article class="project-card">
    <div class="project-card__topline">
      <span class="project-card__status">Codex Skills</span>
      <span class="project-card__language">Python</span>
    </div>
    <h2>codex_ppt_skill</h2>
    <p>
      把粗略 PPT 想法转成 image-only PowerPoint 的技能组合：先确认 deck spec，
      再生成整页图片并组装为 PPTX。
    </p>
    <ul>
      <li><code>ppt-brief-builder</code> 用来澄清每页内容并生成 deck spec。</li>
      <li><code>gpt-image-ppt</code> 负责提示词、视觉迭代、contact sheet 和 PPTX 组装。</li>
      <li>适合快速产出视觉统一、可直接展示的初版幻灯片。</li>
    </ul>
    <div class="project-card__links">
      <a href="https://github.com/Tyxiaoyou/codex_ppt_skill">GitHub</a>
    </div>
  </article>

  <article class="project-card">
    <div class="project-card__topline">
      <span class="project-card__status">CLI Tool</span>
      <span class="project-card__language">Python</span>
    </div>
    <h2>codex-session-manager</h2>
    <p>
      一个无第三方依赖的本地 Codex session 元数据管理工具，用来列出、迁移、复制或恢复 session metadata。
    </p>
    <ul>
      <li>支持按项目、provider、标题、归档状态筛选 session。</li>
      <li>同步更新 SQLite 索引和 JSONL 里的 session metadata。</li>
      <li>提供 dry-run 和 manifest restore，降低误改风险。</li>
    </ul>
    <div class="project-card__links">
      <a href="https://github.com/Tyxiaoyou/codex-session-manager">GitHub</a>
    </div>
  </article>
</section>
{{< /rawhtml >}}
