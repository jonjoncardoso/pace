# <picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="23"></picture>

Like many educators, we worry about students using general-purpose chatbots for studying. AI can be a good learning tool, but unless students stay acutely aware of their own thinking while they use it and have good AI literacy<sup>[<a name="cite-1a" href="#ref-1">1</a>]</sup>, they can skip the [desirable difficulties](https://jonjoncardoso.github.io/blog/posts/2026-04-11-performance-vs-learning.html) we engineer in our courses and fall into unproductive cognitive offloading<sup>[<a name="cite-2a" href="#ref-2">2</a>, <a name="cite-3a" href="#ref-3">3</a>]</sup>, or cognitive surrender<sup>[<a name="cite-4a" href="#ref-4">4</a>]</sup>. The learning modes in the major chatbot platforms don't solve this. Even if your students upload all the course material, the chatbot won't know why you teach it in that order, or when you want them to work something out for themselves. Students also get frustrated with "Socratic" chatbots when all they get is one question after another<sup>[<a name="cite-5a" href="#ref-5">5</a>]</sup>. We made <picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="11"></picture> because we think the person teaching the course should decide how a chatbot tutors their students.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="11"></picture> is a method, built entirely on prompts and text files, for configuring a chatbot tutor that respects the order of your course and the way you teach it. You can set it up on Claude Projects or ChatGPT Projects. As with anything built on LLMs, the tutor can drift from its instructions, mostly in long conversations. _(I am building an app version that will give instructors more control of the tutor behaviour)_.

<a href="https://jonjoncardoso.github.io/pace/"><img src="images/pace-page.png" alt="The Pace page, with a student in an accounting course asking why prepaid insurance is not an expense, the tutor's reply built on a kayak shop that pays for a year of insurance, and handwritten notes on the instructor's choices"></a>

[<img src="images/link-external.svg" width="14" height="14" alt=""> Check out our <picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="11"></picture> page](https://jonjoncardoso.github.io/pace/)

## What is in this repository

To configure a tutor for your students, you create a project in Claude or ChatGPT and add a few text files to it. One file is about your teaching philosophy, one is about how to respond to each kind of question, and there is one for each week. You can write them in three ways:

- **Get interviewed.** [`skills/pace/`](skills/pace/) is a skill, which is a folder of instructions that you add to Claude or to a coding tool such as Claude Code. You answer questions about your course, one at a time, and at the end you have the files to add to your project. See [how to install it](#install-the-skill).
- **Write them yourself.** Read our [example course](skills/pace/example-course/), Programming with Data, then fill in the [blank templates](skills/pace/templates/).
- **Paste a prompt.** [Steven Williams's guide for LSE staff](docs/lse-chatbot-tutor-guide.pdf) has three prompts that you can paste into a chatbot, with nothing to install. The interview grew out of them.

Leave model answers and mark schemes out of the files. In a shared Claude project, for example, students can open them.

## Install the skill

### Claude, in a browser or the desktop app

In Claude's menus, the skill is called a "plugin", and this GitHub page is the "marketplace" you get it from. It works on any plan.

1. Open [Customize](https://claude.ai/customize) and go to **Plugins**.
2. Click **Add**, then **Add marketplace**, then **Add from a repository**.
3. Paste `jonjoncardoso/pace`, the name of this page on GitHub, and add it.
4. In the **Discover** tab, select Pace and click **Add**.
5. In Settings > Capabilities, check that **Code execution and file creation** is on.
6. Start a new conversation, attach your syllabus and type "Help me set up a tutor for my course".

If you can't add it and your university manages your Claude account, ask the administrator to allow it.

### Claude Code

1. Run this in a terminal:

   ```
   claude plugin install pace --marketplace https://github.com/jonjoncardoso/pace.git
   ```

2. Open Claude Code in the folder with your syllabus and type "Help me set up a tutor for my course".

### ChatGPT and Gemini

We haven't tested the skill there yet. Paste the prompts from [Steven's guide](docs/lse-chatbot-tutor-guide.pdf) for now.

In our preprint, we describe the building blocks of <picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="11"></picture> and show many examples from students' conversations with the tutor in [DS105W](https://lse-dsi.github.io/DS105/2025-2026/winter-term/), an undergraduate data science course at LSE. If you use <picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="11"></picture> in your course or research, please cite it:

> _Jon Cardoso-Silva, Steven Williams, **Beyond Socratic modes: designing a chatbot tutor around the course's sequence and pedagogy**, SSRN preprint, 2026, [https://ssrn.com/abstract=7825911](https://ssrn.com/abstract=7825911)_

## References

- <a name="ref-1"></a>[1] _Ad Hoc Committee on AI Use in Teaching, Learning, and Research Training, **AI and education**, Massachusetts Institute of Technology report, 13 August 2026, [https://aiandeducation.mit.edu/report/](https://aiandeducation.mit.edu/report/)_ <sup>[↑](#cite-1a)</sup>
- <a name="ref-2"></a>[2] _Dorottya Sallai, Jon Cardoso-Silva, Marcos Barreto, Francesca Panero, Ghita Berrada, Sara Luxmoore, **Approach generative AI tools proactively or risk bypassing the learning process in higher education**, LSE Public Policy Review, 3(3), 7, 2024, [https://doi.org/10.31389/lseppr.108](https://doi.org/10.31389/lseppr.108)_ <sup>[↑](#cite-2a)</sup>
- <a name="ref-3"></a>[3] _Jon Cardoso-Silva, Dorottya Sallai, Casey Kearney, Francesca Panero, Marcos E. Barreto, **Mapping student-GenAI interactions onto experiential learning: the GENIAL framework**, SSRN preprint, 2025, [https://doi.org/10.2139/ssrn.5674422](https://doi.org/10.2139/ssrn.5674422)_ <sup>[↑](#cite-3a)</sup>
- <a name="ref-4"></a>[4] _Steven D. Shaw, Gideon Nave, **Thinking—fast, slow, and artificial: how AI is reshaping human reasoning and the rise of cognitive surrender**, PsyArXiv preprint, 2026, [https://doi.org/10.31234/osf.io/yk25n_v1](https://doi.org/10.31234/osf.io/yk25n_v1)_ <sup>[↑](#cite-4a)</sup>
- <a name="ref-5"></a>[5] _Jon Cardoso-Silva, Johannes Ruf, **Coexistence of mathematical reasoning and cognitive offloading: a longitudinal case study of one student's chatbot use across a term of proof-based mathematics**, SSRN preprint, 2026, [https://doi.org/10.2139/ssrn.7608220](https://doi.org/10.2139/ssrn.7608220)_ <sup>[↑](#cite-5a)</sup>


## Licence

You may copy and adapt this README and the files in `skills/` for your own course under CC BY 4.0 ([LICENSE](LICENSE)), if you credit Jon Cardoso-Silva and Steven Williams. The guide in `docs/` belongs to LSE, and you may not reuse it under this licence. The small icons we use in this and other markdown pages are from Microsoft's [codicons](https://github.com/microsoft/vscode-codicons), under CC BY 4.0.
