<!-- ═══════════════════════════════  HEADER  ═══════════════════════════════ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:3b1d6e,100:7c3aed&height=210&section=header&text=Rishaank%20Gupta&fontSize=58&fontColor=ffffff&fontAlignY=36&desc=interpretability%20%C2%B7%20security%20research%20%C2%B7%20language%20design&descSize=17&descAlignY=58&animation=fadeIn" width="100%" alt="Rishaank Gupta" />

<a href="https://github.com/rishaankgupta">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=19&duration=3200&pause=900&color=A78BFA&center=true&vCenter=true&width=640&lines=I+train+sparse+autoencoders+to+see+inside+LLMs.;I+find+bugs+in+code+other+people+trust.;I+built+a+programming+language+in+Hinglish.;Class+11.+Ballia%2C+UP.+Mostly+on+an+Android+phone." alt="Typing intro" />
</a>

<br/>

<a href="https://arxiv.org/abs/2603.16440"><img src="https://img.shields.io/badge/arXiv-2603.16440-b31b1b?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"/></a>
<a href="https://www.cve.org/CVERecord?id=CVE-2026-130901"><img src="https://img.shields.io/badge/CVE-2026--130901-0d1117?style=flat-square&logo=hackthebox&logoColor=9FEF00" alt="CVE-2026-130901"/></a>
<a href="https://mastodon.social/@bagder/117625038197906358"><img src="https://img.shields.io/badge/curl-commit%20author%20%231586-073551?style=flat-square&logo=curl&logoColor=white" alt="curl commit author 1586"/></a>
<a href="https://pypi.org/project/codesi-lang/"><img src="https://img.shields.io/badge/PyPI-codesi--lang-3775A9?style=flat-square&logo=pypi&logoColor=white" alt="PyPI"/></a>

</div>

<br/>

<!-- ═══════════════════════════════  ABOUT  ═══════════════════════════════ -->

### 👋 Hi, I'm Rishaank.

I'm a Class 11 student (PCM) at Gyan Peethika School in **Ballia, Uttar Pradesh**. My school has no coding club and I have no lab, so I learn by picking a question that bothers me and following it until I understand it, or until I can show the obvious answer is wrong.

Almost everything on this profile was written on an **Android phone**, in Termux.

So far that has led to:

- a **sole-author arXiv paper** on how LLMs can be compressed;
- **security fixes credited to me** by AWS, Samlify and vltpkg, and a patch **merged into curl**;
- a **programming language** you can write in Hinglish.

<br/>

<!-- ═══════════════════════════════  RESEARCH  ═══════════════════════════════ -->

## 🔬 Research

<table>
<tr>
<td>

**[Capability-Guided Compression: Toward Interpretability-Aware Budget Allocation for Large Language Models](https://arxiv.org/abs/2603.16440)**
<br/><sub>Rishaank Gupta · sole author · arXiv:2603.16440 [cs.LG] · March 2026</sub>

When you prune an LLM, which parts can you safely cut? I defined **capability density**, a measure of how much distinct, consistent work a transformer component does, built from its sparse-autoencoder features.

- Trained **384 TopK sparse autoencoders**, one per attention head of GPT-2 Medium.
- Capability density turned out to be **statistically independent** of Wanda importance scores (Spearman ρ = −0.054, n = 384). It measures something the standard pruning signal misses.
- **Negative result, reported plainly:** density-guided pruning did not beat uniform pruning (perplexity 27.87 vs 27.57). The paper diagnoses why and proposes a better test bed: larger models with pretrained SAEs.
- No advisor and no institutional compute.

</td>
</tr>
</table>

<sub>Earlier: co-author, <a href="https://doi.org/10.5281/zenodo.16850099"><i>Humanoid Robots with Neuroadaptive Emotional Empathy</i></a> (Zenodo, 2025).</sub>

<br/>

<!-- ═══════════════════════════════  SECURITY  ═══════════════════════════════ -->

## 🛡️ Security research

I read code that other people depend on and look for the places where it trusts input it shouldn't. Every finding below was fixed by the maintainers and is publicly credited.

| Project | What I found or fixed | Public credit |
|:--|:--|:--|
| ☁️ **AWS Labs** · document-loader MCP server | Path traversal: the tool could read files outside its allowed folder | [CVE-2026-130901](https://www.cve.org/CVERecord?id=CVE-2026-130901) · [AWS bulletin](https://aws.amazon.com/security/security-bulletins/2026-195-aws/) · [advisory](https://github.com/awslabs/mcp/security/advisories/GHSA-9wg4-8hq4-rfwv) |
| 🌀 **curl** | Kept SSH usernames out of ordinary verbose output; they now appear only with explicit SSH tracing | Merged upstream: [commit 19480eb](https://github.com/curl/curl/commit/19480eb94d) ([PR #22922](https://github.com/curl/curl/pull/22922)) · [welcomed as commit author #1586](https://mastodon.social/@bagder/117625038197906358) by Daniel Stenberg |
| 🔐 **Samlify** · SAML login library | Login responses accepted without a signed `InResponseTo` check | [v2.15.0 release notes](https://github.com/tngan/samlify/releases/tag/v2.15.0) (GHSA-wj54-2vfp-35f2) |
| 📦 **vltpkg** · package manager | Command injection in CI: a crafted branch name could run commands | [GHSA-693f-5m3c-973f](https://github.com/vltpkg/vltpkg/security/advisories/GHSA-693f-5m3c-973f) · [fix](https://github.com/vltpkg/vltpkg/pull/1796) |
| 🤖 **Claude-Skills** | Same class of shell injection in a GitHub workflow template | [fix PR #35](https://github.com/borghei/Claude-Skills/pull/35) · credited in README |
| 🍽️ **Restaurant_IMS** | SQL injection | [CVE-2026-115999](https://vuldb.com/?id.426096) (VulDB) |

<sub>More findings are in coordinated disclosure with <b>VulnCheck</b>; details stay private until they're fixed.</sub>

<br/>

<!-- ═══════════════════════════════  BUILDS  ═══════════════════════════════ -->

## 🛠️ Things I've built

<table>
<tr>
<td width="50%" valign="top">

### 🗣️ [Codesi](https://github.com/codesi-lang/codesi)
**A programming language in Hinglish.**
An interpreter written in Python, so you can code in the language you actually think in. It has auto-correction for typos (phonetic matching with confidence scores) and a **time-travel debugger** that records every step so you can replay a program backwards.

<sub>`pip install codesi-lang` · Windows installer · runs on Termux</sub><br/>
<a href="https://thecodesi.cv"><img src="https://img.shields.io/badge/site-thecodesi.cv-7c3aed?style=flat-square"/></a>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>

</td>
<td width="50%" valign="top">

### 🩻 [BodyMaps CT Viewer](https://github.com/rishaankgupta/ct-viewer)
**A CT scan viewer that runs entirely in your browser.**
I wrote the NIfTI file parsing, intensity windowing and multi-plane rendering from scratch, without a medical-imaging library. Your scan never leaves your machine.

<br/><br/>
<a href="https://ct-viewer-ebon.vercel.app"><img src="https://img.shields.io/badge/live-demo-7c3aed?style=flat-square"/></a>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌐 [Mixingo](https://mixingo.dev) <sub><kbd>in development</kbd></sub>
**Translation for how people actually talk.**
Hinglish, Spanglish, Taglish and Arabizi, translated so the tone and register survive instead of coming out word for word. A private beta for university and hackathon students opens soon.

<br/>
<a href="https://mixingo.dev"><img src="https://img.shields.io/badge/site-mixingo.dev-7c3aed?style=flat-square"/></a>
<img src="https://img.shields.io/badge/status-pre--launch-f59e0b?style=flat-square"/>

</td>
<td width="50%" valign="top">

### 🏛️ [Sarkari Babu](https://github.com/rishaankgupta/SarkariBabu)
**Government jobs and exams, in one place.**
A full-stack portal for job notifications, admit cards, results, answer keys, scholarships and schemes across 18 categories. An admin dashboard publishes new listings without a redeploy. Installable as a PWA.

<a href="https://sarkaribabu.vercel.app"><img src="https://img.shields.io/badge/live-site-7c3aed?style=flat-square"/></a>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>

</td>
</tr>
</table>

<br/>

<!-- ═══════════════════════════════  TOOLBOX  ═══════════════════════════════ -->

## ⚡ Electronics

Before I wrote interpreters, I wired sensors. I built these at school with my electronics mentor, **Pankaj Kumar**.

<table>
<tr>
<td width="33%" valign="top" align="center">

### 🔥
**Fire-extinguishing robot**
<br/><sub>Ultrasonic, flame and smoke sensors drive a pump that puts the fire out.</sub>

</td>
<td width="33%" valign="top" align="center">

### 🚗
**Obstacle-stopping car**
<br/><sub>Senses what's ahead and stops before it hits it.</sub>

</td>
<td width="33%" valign="top" align="center">

### 🌡️
**Temperature & humidity monitor**
<br/><sub>Keeps track of a room's temperature and humidity.</sub>

</td>
</tr>
</table>

<div align="center">
<a href="https://drive.google.com/file/d/1tnX-16Rly4_TQD2tY1St_pLfmAwqWA2c/view"><img src="https://img.shields.io/badge/photos%20%26%20build%20notes-view-00979D?style=flat-square&logo=arduino&logoColor=white" alt="Photos and build notes"/></a>
</div>

<br/>

## 🧰 Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=py,ts,js,html,css,latex,pytorch,nextjs,react,nodejs,tailwind,linux,bash,git,github,vercel,arduino&perline=9" alt="Skills"/>

<sub>sparse autoencoders · LLM pruning · statistical analysis · interpreter design · REST APIs · PyPI packaging</sub>

</div>

<br/>

<!-- ═══════════════════════════════  OFF-SCREEN  ═══════════════════════════════ -->

## 🧭 Away from the keyboard

- 🧪 **CBSE Science Exhibition 2026–27, regional round.** *VIPAREET*: modelling the **Braess paradox** (why adding a road can slow everyone down) with springs, strings and a classroom route game.
- 🏁 **Round 2** of IIT Gandhinagar's *BrainWiz* and IIT Bombay's *The Vault* pitch competition.
- 🎓 Class 10 boards: **94.4%**, first in a class of 100+.
- 💪 Undefeated at arm wrestling and badminton in school and around the neighbourhood. No CVE for that one, you'll have to trust me.

<br/>

<!-- ═══════════════════════════════  STATS  ═══════════════════════════════ -->

## 📊 GitHub stats

<div align="center">
<img height="165" src="https://github-readme-stats.shion.dev/api?username=rishaankgupta&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&bg_color=0d1117&title_color=a78bfa&icon_color=7c3aed&text_color=c9d1d9" alt="GitHub stats"/>
<img height="165" src="https://github-readme-stats.shion.dev/api/top-langs/?username=rishaankgupta&layout=compact&hide_border=true&bg_color=0d1117&title_color=a78bfa&text_color=c9d1d9" alt="Top languages"/>
<br/>
<img src="https://streak-stats.demolab.com/?user=rishaankgupta&hide_border=true&background=0d1117&ring=7c3aed&fire=a78bfa&currStreakLabel=a78bfa&sideLabels=c9d1d9&currStreakNum=ffffff&sideNums=ffffff&dates=8b949e" alt="Streak"/>
</div>

<br/>

<!-- ═══════════════════════════════  CONTACT  ═══════════════════════════════ -->

<div align="center">

### Let's talk

If you're working on interpretability, security, or a problem most people walk past, I'd like to hear about it.

<a href="mailto:site.rishaank@gmail.com"><img src="https://img.shields.io/badge/Email-site.rishaank%40gmail.com-7c3aed?style=for-the-badge&logo=gmail&logoColor=white"/></a>
<a href="https://linkedin.com/in/rishaank"><img src="https://img.shields.io/badge/LinkedIn-rishaank-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>

<sub>Like what I build? <a href="https://buymeacoffee.com/rishaank">Buy me a coffee ☕</a></sub>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:3b1d6e,100:0d1117&height=110&section=footer" width="100%"/>

</div>
