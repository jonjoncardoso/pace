# <picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="23"></picture>

Like many educators, we worry about students using general-purpose chatbots for studying. AI can be a good learning tool, but unless students stay acutely aware of their own thinking while they use it and have good AI literacy<sup>[<a name="cite-1a" href="#ref-1">1</a>]</sup>, they can skip the [desirable difficulties](https://jonjoncardoso.github.io/blog/posts/2026-04-11-performance-vs-learning.html) we engineer in our courses and fall into unproductive cognitive offloading<sup>[<a name="cite-2a" href="#ref-2">2</a>, <a name="cite-3a" href="#ref-3">3</a>]</sup>, or cognitive surrender<sup>[<a name="cite-4a" href="#ref-4">4</a>]</sup>. The major chatbot platforms now have learning modes that ask students questions before giving an answer. Students get frustrated with "Socratic" chatbots when all they get is one question after another<sup>[<a name="cite-5a" href="#ref-5">5</a>]</sup>. Even if your students upload all the course material, the chatbot won't know why you teach it in that order, or when you want them to work something out for themselves. We made <picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="11"></picture> to help you set up a chatbot that is more aligned with your course and your teaching philosophy.

<picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="11"></picture> is a method, built entirely on prompts and text files, for configuring a chatbot tutor that respects the order of your course and the way you teach it. You can set it up on Claude Projects or ChatGPT Projects. As with anything built on LLMs, the tutor can drift from its instructions, mostly in long conversations. _(I am building an app version that will give instructors more control of the tutor behaviour)_.

<a href="https://jonjoncardoso.github.io/pace/"><img src="images/pace-page.png" alt="The Pace page, with a student in an accounting course asking why prepaid insurance is not an expense, the tutor's reply built on a kayak shop that pays for a year of insurance, and handwritten notes on the instructor's choices"></a>

[<img src="images/link-external.svg" width="14" height="14" alt=""> Check out our <picture><source media="(prefers-color-scheme: dark)" srcset="images/pace-dark.svg"><img src="images/pace-light.svg" alt="Pace" height="11"></picture> page](https://jonjoncardoso.github.io/pace/)

## What is in this repository

To configure a tutor for your students, you create a project in Claude or ChatGPT and add a few text files to it. One file is about your teaching philosophy, one is about how to respond to each kind of question, and there is one for each week. You can write them in three ways:

- **Get interviewed.** [`skills/pace/`](skills/pace/) is a skill, which is a folder of instructions that you add to Claude, ChatGPT, Gemini or a coding tool such as Claude Code. You answer questions about your course, one at a time, and at the end you have the files to add to your project. See [how to install it](#install-the-skill).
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

At the end of the interview, download your files and set up the tutor:

1. Create a [project](https://claude.ai/projects), with the name of your course.
2. Paste the text of `system-prompt.md` under **Instructions**.
3. Under **Context**, click **+** and add the other files.
4. Click **Share** and add your students. They open the project from their own Claude account and start a conversation in it. You can't read their conversations, and neither can other students.

You can only share a project on a Team or Enterprise plan, such as one that your university pays for. On other plans, give your students the files and ask them to follow steps 1 to 3 in their own account.

### ChatGPT

For the interview, add Pace as a skill if you have a Business, Enterprise or Edu account, such as one that your university pays for:

1. Download [`pace.zip`](https://github.com/jonjoncardoso/pace/raw/main/downloads/pace.zip), which has the whole skill in it.
2. In the menu on the left of ChatGPT, click **Plugins**, then open the **Skills** tab.
3. Click **Add**, then **Upload from your computer**, and select `pace.zip`.
4. Start a new conversation, attach your syllabus and type "Use the Pace skill to help me set up a tutor for my course".

If you can't see **Add** there, ask your administrator to allow skills, or use a project.

On any other account, including a free one, create a project for the interview:

1. Download [`pace.zip`](https://github.com/jonjoncardoso/pace/raw/main/downloads/pace.zip), which has the whole skill in it. Upload it as it is, without unzipping it.
2. Create a project called Pace. In its **Sources** tab, click **Add sources** and upload `pace.zip`.
3. Click "⋯" at the top of the project page, next to **Share**, then **Project settings**. Paste this under **Instructions**:

   ```
   Before EVERY reply, not only the first, unzip pace.zip and read pace/SKILL.md again. Follow SKILL.md exactly, and open the other files in the ZIP when it tells you to.
   ```

4. Start a new conversation in the project, attach your syllabus and type "Help me set up a tutor for my course".

At the end of the interview, download your files and set up the tutor:

1. Create a project for the tutor, with the name of your course.
2. Open its **Project settings** and paste the text of `system-prompt.md` under **Instructions**.
3. In its **Sources** tab, add the other files.
4. Try the tutor yourself, then give your students the files, for example on your course page. Ask each student to follow steps 1 to 3 in their own account.

Don't use the **Share** button for this. In a shared project, students can read each other's conversations.

### Gemini

You can do this on a free account. First, add the skill for the interview:

1. Download [`pace.zip`](https://github.com/jonjoncardoso/pace/raw/main/downloads/pace.zip), which has the whole skill in it. Upload it as it is, without unzipping it.
2. In the menu on the left of Gemini, click **Customise**, then **Skills**.
3. Click **Create**, then **Upload**, and select `pace.zip`.
4. Start a new conversation and type `@pace` in the message box. Select Pace from the list, attach your syllabus and type "Help me set up a tutor for my course".

Gemini only uses the skill if you select it with `@pace` in your first message. On the free plan, you may reach your daily limit before the interview ends. Continue in the same conversation the next day.

At the end of the interview, download your files and set up the tutor as another skill:

1. Go to **Customise**, then **Skills**. Click **Create**, then **Create manually**.
2. Under **Name**, write a short name with hyphens, such as `contract-law-tutor`.
3. Under **Description**, write "The AI tutor for students on my course. Use it for every question about the course."
4. Paste the text of `system-prompt.md` under **Instructions**.
5. Click **Add files** and add the other files, then click **Create**.
6. Try the tutor yourself. Start the conversation by typing `@` and its name.
7. In the "⋯" menu of the skill, click **Download**. Give that file to your students, for example on your course page.

Each student opens **Customise**, then **Skills**, clicks **Create**, then **Upload**, and selects the file. They also start every conversation with `@` and the name of the tutor.

### Claude Code

1. Run this in a terminal:

   ```
   claude plugin install pace --marketplace https://github.com/jonjoncardoso/pace.git
   ```

2. Open Claude Code in the folder with your syllabus and type "Help me set up a tutor for my course".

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
