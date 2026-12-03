### Hi, I'm Rhine 👋

**I tune AI to do one specific job for your business, privately, and show you the numbers.**

I build AI assistants that run on your own computer instead of someone else's cloud, then measure how well they do the job before and after I tune them. Based in Knoxville, TN.

🌐 **[rhinerad.github.io](https://rhinerad.github.io)** has the services and results on one page.

#### What I build

- **Custom AI agents** — an assistant that uses your tools and files to handle a task end to end (sorting email, filling a spreadsheet, drafting tickets).
- **Task tuning** — I take an open model and tune its instructions (DSPy GEPA) or its weights (LoRA) for your one task, then test it on examples it has never seen.
- **Private local setups** — everything runs on hardware you own. Your documents and emails stay in the building.

#### Projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/rhinerad/Home-SOC-"><img src="https://raw.githubusercontent.com/rhinerad/Home-SOC-/main/visuals/homesoc-00-overview.png" alt="HomeSOC overview"></a>
<br><b><a href="https://github.com/rhinerad/Home-SOC-">HomeSOC</a></b> — a home security operations center where local AI reads security alerts and drafts tickets. After tuning, correct verdicts on held-out alerts went from <b>26% to 72%</b>, and bad rule changes slipping past the AI reviewers dropped from <b>45% to 0.4%</b>.
</td>
<td width="50%" valign="top">
<a href="https://github.com/rhinerad/local-agent-core"><img src="https://raw.githubusercontent.com/rhinerad/local-agent-core/main/docs/visuals/local-agent-architecture.png" alt="Local agent architecture"></a>
<br><b><a href="https://github.com/rhinerad/local-agent-core">local-agent-core</a></b> — the AI assistant I run on my own PC every day: tool use, file work, prompt tuning with DSPy, and safety gates so the model can only do what it's allowed to.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/rhinerad/knox-honkers-and-bangers"><img src="https://raw.githubusercontent.com/rhinerad/knox-honkers-and-bangers/main/images/band-crew-2026.jpg" alt="Knox Honkers and Bangers site"></a>
<br><b><a href="https://github.com/rhinerad/knox-honkers-and-bangers">Knox Honkers & Bangers</a></b> — the website for a Knoxville band: shows pulled from the band calendar, a past-shows archive, a gallery and booking info. Plain HTML/CSS, auto-deployed on Cloudflare Pages.
</td>
<td width="50%" valign="top">
<b><a href="https://github.com/rhinerad/Rhine-sMusicHardware2Ableton">Music hardware → Ableton</a></b> — automation that pulls projects off a Digitakt and Boss RC-505/RC-600 loopers and lays them out as one Ableton Live project.
<br><br>
<b><a href="https://github.com/rhinerad/mellotronproject">Mellotron VST</a></b> — a Mellotron-style instrument plugin written in C++.
</td>
</tr>
</table>

#### Demos you can run yourself

Each one tunes a small local model for one office job and scores it against a model ten times its size on test examples it never saw. Sample data, one-command quick start, every number written by the scripts.

- **[ai-email-triage-demo](https://github.com/rhinerad/ai-email-triage-demo)**: sorts a plumbing company's inbox and drafts replies. Fine-tuning took replies ready to send from 13% to 82%.
- **[ai-document-extractor-demo](https://github.com/rhinerad/ai-document-extractor-demo)**: invoice and work-order PDFs to spreadsheet rows. Documents with every field right went from 69% to 99%.
- **[soc-ticket-assistant](https://github.com/rhinerad/soc-ticket-assistant)**: security alerts to plain-English tickets. Here the small model fell short even after tuning (54% right verdicts), so the answer is the 14B model (94%, no attack called harmless).

#### About me

Before this I spent four years as a special-education teacher's assistant and years as a radio DJ, and I'm classically trained in voice. That background is why I explain things in plain English. I work in Python (pandas, Matplotlib, Seaborn, some SQL), and I'm studying education at WGU.

#### Get in touch

📫 Email me at **rhineduran@gmail.com** — tell me the one task you wish a computer would just handle.
