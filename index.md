---
layout: default
---

<style>
.site-nav { display: flex; flex-wrap: wrap; justify-content: space-between; gap: 8px 20px; margin: 0 0 20px; padding: 0 10px 10px; border-bottom: 1px solid #434343; }
@media (max-width: 700px) {
  .site-nav { justify-content: flex-start; }
}
.pg, .pg *, .pg-panel, .pg-panel * { box-sizing: border-box; }
.pg { margin: 0 0 20px; }
.pg-hint { margin: 0 0 10px; color: #999; font-size: 12px; }
.pg-hint-tap, .pg-panel { display: none; }
.pg-lines { display: none; }
.pg-center { margin: 0 0 12px; padding: 14px 16px; border: 2px solid #ffcc00; border-radius: 12px; background: #262626; text-align: center; }
.pg-center-label { display: block; margin-bottom: 6px; color: #ffcc00; font-size: 10px; font-weight: bold; letter-spacing: 0.1em; text-transform: uppercase; }
.pg-question { display: block; color: #fff; font-size: 15px; line-height: 1.35; }
.pg-node { margin: 0 0 12px; padding: 10px 12px; border: 1px solid #444; border-radius: 8px; background: #2b2b2b; outline: none; }
.pg-name { display: block; color: #fff; font-weight: bold; font-size: 14px; line-height: 1.25; }
.pg-gives { display: block; margin-top: 4px; font-size: 12px; line-height: 1.35; }
.pg-where { display: block; margin-top: 4px; color: #999; font-size: 11px; line-height: 1.35; }
.pg-detail { margin-top: 8px; padding-top: 8px; border-top: 1px dashed #555; }
.pg-detail-title { display: none; }
.pg-detail ul { margin: 0; padding: 0; }
.pg-detail li { list-style: none; margin: 0 0 3px; font-size: 12px; line-height: 1.35; }
@media (max-width: 700px) {
  /* compact pentagon: same geometry as desktop, expressed in percentages of the width */
  .pg { position: relative; display: grid; width: 100%; max-width: 440px; aspect-ratio: 650 / 550; margin: 0 auto 20px; }
  .pg > * { grid-area: 1 / 1; justify-self: start; align-self: start; }
  .pg-lines { display: block; width: 100%; height: 100%; }
  .pg-lines polygon { fill: rgba(255, 204, 0, 0.03); stroke: rgba(255, 204, 0, 0.5); stroke-width: 1.5; }
  .pg-lines line { stroke: rgba(255, 204, 0, 0.35); stroke-width: 1; stroke-dasharray: 3 5; }
  .pg-center { display: flex; flex-direction: column; justify-content: center; width: 32.3%; aspect-ratio: 1; margin: 29.2% 0 0 33.8%; padding: 3%; border-radius: 50%; }
  .pg-center-label { display: none; }
  .pg-question { font-size: clamp(7.5px, 2.3vw, 10px); line-height: 1.3; }
  .pg-node { display: flex; flex-direction: column; justify-content: center; width: 30.8%; aspect-ratio: 200 / 130; margin: 0; padding: 3px 5px; cursor: pointer; -webkit-tap-highlight-color: transparent; }
  .pg-node.is-open { border-color: #ffcc00; background: #333; }
  .pg-name { font-size: clamp(9px, 3.1vw, 12.5px); line-height: 1.2; }
  .pg-gives, .pg-where, .pg-detail { display: none; }
  .pg-hint-hover { display: none; }
  .pg-hint-tap { display: inline; }
  .pg-panel { display: block; width: 100%; max-width: 440px; margin: -6px auto 20px; padding: 12px 14px; border: 1px solid #ffcc00; border-radius: 12px; background: #1c1c1c; }
  .pg-panel[hidden] { display: none; }
  .pg-panel-name { display: block; color: #ffcc00; font-size: 11px; font-weight: bold; letter-spacing: 0.08em; text-transform: uppercase; }
  .pg-panel-gives { display: block; margin-top: 4px; font-size: 12px; line-height: 1.35; }
  .pg-panel-where { display: block; margin-top: 3px; color: #999; font-size: 11px; }
  .pg-panel ul { margin: 8px 0 0; padding: 8px 0 0; border-top: 1px dashed #555; }
  .pg-panel li { list-style: none; margin: 0 0 3px; font-size: 12px; line-height: 1.35; }
  .pg-n1 { margin: 0.8% 0 0 34.6%; }
  .pg-n2 { margin: 24.6% 0 0 67.5%; }
  .pg-n3 { margin: 63.4% 0 0 54.9%; }
  .pg-n4 { margin: 63.4% 0 0 14.3%; }
  .pg-n5 { margin: 24.6% 0 0 1.7%; }
}
@media (min-width: 701px) {
  .pg { position: relative; display: grid; width: 650px; height: 550px; margin: 0 auto 20px; }
  .pg > * { grid-area: 1 / 1; justify-self: start; align-self: start; }
  .pg-lines { display: block; width: 650px; height: 550px; }
  .pg-lines polygon { fill: rgba(255, 204, 0, 0.03); stroke: rgba(255, 204, 0, 0.5); stroke-width: 1.5; }
  .pg-lines line { stroke: rgba(255, 204, 0, 0.35); stroke-width: 1; stroke-dasharray: 3 5; }
  .pg-center { display: flex; flex-direction: column; justify-content: center; width: 210px; height: 210px; margin: 190px 0 0 220px; padding: 24px; border-radius: 50%; }
  .pg-node { display: flex; flex-direction: column; justify-content: center; width: 200px; height: 130px; cursor: default; }
  .pg-node:hover, .pg-node:focus { border-color: #ffcc00; background: #333; }
  .pg-n1 { margin: 5px 0 0 225px; }
  .pg-n2 { margin: 160px 0 0 439px; }
  .pg-n3 { margin: 412px 0 0 357px; }
  .pg-n4 { margin: 412px 0 0 93px; }
  .pg-n5 { margin: 160px 0 0 11px; }
  .pg-detail { display: none; position: absolute; z-index: 5; left: 325px; top: 295px; width: 222px; margin: 0; padding: 14px; transform: translate(-50%, -50%); border: 1px solid #ffcc00; border-radius: 12px; background: #1c1c1c; box-shadow: 0 6px 24px rgba(0, 0, 0, 0.6); }
  .pg-node:hover .pg-detail, .pg-node:focus .pg-detail { display: block; }
  .pg:hover .pg-node:focus:not(:hover) .pg-detail { display: none; }
  .pg-detail-title { display: block; margin-bottom: 8px; color: #ffcc00; font-size: 11px; font-weight: bold; letter-spacing: 0.08em; text-transform: uppercase; }
  .pg-detail li { margin-bottom: 4px; }
}
@media (min-width: 1040px) {
  /* scale() does not change layout height, so the extra 25% goes into the bottom margin */
  .pg { transform: scale(1.25); transform-origin: top center; margin-bottom: 158px; }
}
</style>

<nav class="site-nav">
<a href="/story.html">My Story</a>
<a href="/pubs.html">Publications</a>
<a href="/docs/Angel_Huang_CV.pdf">CV</a>
<a href="https://www.linkedin.com/in/angel-wei-huang">LinkedIn</a>
<a href="https://scholar.google.com/citations?user=1cMKYfAAAAAJ&amp;hl=en">Google Scholar</a>
<a href="https://github.com/angelvv">GitHub</a>
<a href="/contact.html">Contact</a>
</nav>

## Who am I

I am Wei (Angel) Huang, a data scientist and neuroscientist. I build machine learning and statistical models for brain signals, wearable sensor data, and electronic health records (EHRs).

I am currently a Senior Data Scientist at Pearson. Before that I was an AI Health Fellow at Duke University (2022–2025). I earned a Ph.D. in Neuroscience with a minor in Statistics at the University of North Carolina at Chapel Hill, in the lab of Dr. Flavio Fröhlich. I also hold an MPA in Health Policy and Management from New York University and a BA in Economics from Renmin University.

How does an economics major end up modeling attention? Read [the story behind the work](/story.html).

## Five disciplines. One central question.

Each stage of my training and work added one discipline, and all five serve the same question.

<p class="pg-hint"><span class="pg-hint-hover">Hover over a discipline to see the specific methods behind it.</span><span class="pg-hint-tap">Tap a discipline to see the specific methods behind it.</span></p>
<div class="pg">
<svg class="pg-lines" viewBox="0 0 650 550" aria-hidden="true">
<polygon points="325,70 539,225.5 457.3,477 192.7,477 111,225.5" />
<line x1="325" y1="295" x2="325" y2="70" />
<line x1="325" y1="295" x2="539" y2="225.5" />
<line x1="325" y1="295" x2="457.3" y2="477" />
<line x1="325" y1="295" x2="192.7" y2="477" />
<line x1="325" y1="295" x2="111" y2="225.5" />
</svg>
<div class="pg-center">
<span class="pg-center-label">The central question</span>
<span class="pg-question">How can we better understand and support children whose brains work differently?</span>
</div>
<div class="pg-node pg-n1" tabindex="0">
<span class="pg-name">Economics &amp; policy</span>
<span class="pg-gives">Population-level thinking, health systems, social determinants</span>
<span class="pg-where">Renmin U · NYU (2008–2014)</span>
<div class="pg-detail">
<span class="pg-detail-title">Economics &amp; policy</span>
<ul>
<li>Survey and interview research (546 families)</li>
<li>Randomized field studies</li>
<li>Health policy analysis</li>
<li>Hospital infection surveillance</li>
<li>Survival analysis</li>
<li>Stata, SPSS</li>
</ul>
</div>
</div>
<div class="pg-node pg-n2" tabindex="0">
<span class="pg-name">Clinical neuroscience</span>
<span class="pg-gives">Human cognition, language and attention, patient phenotyping</span>
<span class="pg-where">Northwestern U (2014–2016)</span>
<div class="pg-detail">
<span class="pg-detail-title">Clinical neuroscience</span>
<ul>
<li>Eye-tracking experiments (EyeLink)</li>
<li>Primary progressive aphasia</li>
<li>Visual search and word comprehension</li>
<li>Experiment programming in MATLAB</li>
<li>Testing sessions with patients</li>
</ul>
</div>
</div>
<div class="pg-node pg-n3" tabindex="0">
<span class="pg-name">Computational neuroscience</span>
<span class="pg-gives">Neural recordings, brain stimulation, mechanisms of attention</span>
<span class="pg-where">UNC Chapel Hill (2016–2022)</span>
<div class="pg-detail">
<span class="pg-detail-title">Computational neuroscience</span>
<ul>
<li>Electrophysiology (LFP, spikes)</li>
<li>Human ECoG</li>
<li>Optogenetics and tACS</li>
<li>Signal processing and time-series analysis</li>
<li>Spiking network models (Brian2)</li>
<li>Statistics (PhD minor)</li>
<li>NIH F31 grant, first-author papers</li>
</ul>
</div>
</div>
<div class="pg-node pg-n4" tabindex="0">
<span class="pg-name">AI &amp; health</span>
<span class="pg-gives">Machine learning, clinical prediction, statistics</span>
<span class="pg-where">Duke U (2022–2025)</span>
<div class="pg-detail">
<span class="pg-detail-title">AI &amp; health</span>
<ul>
<li>EHR and claims data (SQL)</li>
<li>Python, PyTorch, scikit-learn</li>
<li>Conditional multi-label models</li>
<li>Contrastive learning with LLMs</li>
<li>Statistical modeling (GEE, survival)</li>
<li>Causal inference</li>
<li>Interpretability (SHAP)</li>
<li>Autism and neurodevelopment</li>
</ul>
</div>
</div>
<div class="pg-node pg-n5" tabindex="0">
<span class="pg-name">Applied AI/ML</span>
<span class="pg-gives">Wearables, production ML, LLMs, real-world products</span>
<span class="pg-where">Pearson (2025–present)</span>
<div class="pg-detail">
<span class="pg-detail-title">Applied AI/ML</span>
<ul>
<li>Human activity recognition</li>
<li>Fidget detection from sensor data</li>
<li>Inference pipelines on AWS</li>
<li>LLM reporting on Amazon Bedrock</li>
<li>LLM evaluation and safeguards</li>
<li>Longitudinal analysis of user behavior</li>
<li>Cursor, VS Code, Claude Code</li>
</ul>
</div>
</div>
</div>
<div class="pg-panel" hidden></div>
<script>
(function () {
var pg = document.querySelector('.pg');
if (!pg) return;
var panel = document.querySelector('.pg-panel');
var nodes = pg.querySelectorAll('.pg-node');
var phone = window.matchMedia('(max-width: 700px)');
function closePanel() {
panel.hidden = true;
nodes.forEach(function (n) { n.classList.remove('is-open'); });
}
function line(cls, text) {
var s = document.createElement('span');
s.className = cls;
s.textContent = text;
return s;
}
nodes.forEach(function (n) {
n.addEventListener('click', function (e) {
if (!phone.matches) return;
e.stopPropagation();
var wasOpen = n.classList.contains('is-open');
closePanel();
if (wasOpen) return;
n.classList.add('is-open');
panel.textContent = '';
panel.appendChild(line('pg-panel-name', n.querySelector('.pg-name').textContent));
panel.appendChild(line('pg-panel-gives', n.querySelector('.pg-gives').textContent));
panel.appendChild(line('pg-panel-where', n.querySelector('.pg-where').textContent));
panel.appendChild(n.querySelector('.pg-detail ul').cloneNode(true));
panel.hidden = false;
});
});
panel.addEventListener('click', function (e) { e.stopPropagation(); });
document.addEventListener('click', closePanel);
phone.addEventListener('change', closePanel);
})();
</script>

## Current work

At Pearson I lead machine learning development for wearable-based human activity recognition, fidget detection, and behavioral monitoring, from study design and data collection through model training, validation, and production optimization. I work with engineering and SRE teams to deploy these models on AWS as scalable inference pipelines.

I also led the development of an LLM-based reporting system that turns behavioral data into personalized, actionable summaries, with automated evaluation, deterministic validation, and responsible AI safeguards. Alongside the modeling work, I run large-scale longitudinal analyses of attention, engagement, and behavioral improvement to inform product decisions.

## Health data science

As an AI Health Fellow at Duke, I worked with clinical collaborators on several projects using EHR, claims, and public records data.

- **Autism diagnosis prediction** (Autism Center of Excellence). I developed a conditional multi-label model that uses related neurodevelopmental conditions to improve prediction of autism diagnosis, a rare outcome ([Huang et al., 2024, *Journal of Biomedical Informatics*](https://doi.org/10.1016/j.jbi.2024.104711)). I also studied how co-occurring neurodevelopmental conditions relate to the timing of autism diagnosis ([Coffman et al., 2026, *Autism Research*](https://doi.org/10.1002/aur.70365)), and explored combining clinical notes and medical codes using large language models and contrastive learning.
- **Health equity in diabetes care** (CACHE Health Equity Program). I built an analytic cohort from EHR data and analyzed therapeutic inertia and disparities in prescribing of cardiorenal protective medications for patients with type 2 diabetes ([German et al., 2026, *BMJ Open Diabetes Research & Care*](https://doi.org/10.1136/bmjdrc-2025-005546)).
- **Veteran deaths of despair** (Operation Deep Dive, with America's Warrior Partnership). I analyzed Department of Defense and state death certificate data to identify factors associated with deaths of despair among former military members.
- **Hospital length of stay** (Duke Health quality analytics). I analyzed outlier lengths of stay to identify opportunities for improvement in specific diagnosis groups.

## Doctoral research

My doctoral and postdoctoral work at UNC Chapel Hill focused on the brain oscillations that support sustained attention and on how brain stimulation engages them.

- **Thalamo-cortical oscillations and sustained attention.** Using large-scale neural recordings and behavioral data, I studied the causal role of oscillations in the visual thalamo-cortical network during sustained attention ([Huang et al., 2024, *Current Biology*](https://doi.org/10.1016/j.cub.2023.12.067)).
- **How transcranial alternating current stimulation acts on neurons.** We showed that stimulation entrains alpha oscillations by preferential phase synchronization of fast-spiking cortical neurons to the stimulation waveform ([Huang, Stitt et al., 2021, *Nature Communications*](https://doi.org/10.1038/s41467-021-23021-2)).
- **Stimulation and working memory in humans.** I analyzed electrocorticographic (ECoG) recordings from patients with drug-resistant epilepsy to study how multi-site cortical stimulation affects working memory ([Alagapan et al., 2019, *Cell Reports*](https://doi.org/10.1016/j.celrep.2019.10.072)).

The full list is on the [publications page](/pubs.html).

## Funding and awards

- NIMH F31 Ruth L. Kirschstein Predoctoral Individual National Research Service Award, Principal Investigator (2020–2022)
- NIH T32 Predoctoral Training Grant (2016–2018)
- Graduate Degree Completion Grant, Advanced Research Projects Agency, UNC Chapel Hill (2021)
- Graduate Student Mentor Award for Excellence in Mentoring Undergraduates, UNC Chapel Hill (2019)
- Trainee Professional Development Award, Society for Neuroscience (2018)
- Ellen Schall Experience Fund Fellow, New York University (2013)

## Mentoring and service

- Mentored 18 graduate and undergraduate researchers at Duke and UNC Chapel Hill, resulting in 11 collaborative publications and poster presentations.
- Co-organized the Carolina Neurostimulation Conference (2018) and the Integrative Neurostimulation Conference (2020), both in Chapel Hill, NC.
- Co-organized the First National Conference on Families of Children with Autism and Social Assistance Organizations, Beijing, China (December 2011).

## Code

- [RetainmentProject_TeamDataScience](https://github.com/angelvv/RetainmentProject_TeamDataScience): machine learning to predict student retention.
- [AlgonautsVideo2021_KaggleChallenge](https://github.com/angelvv/AlgonautsVideo2021_KaggleChallenge): Jupyter notebook for analyzing an fMRI and video dataset.
- More on [GitHub](https://github.com/angelvv).
