[Home](https://aasthaagrawa.github.io/aastha-portfolio/) | [Visualization gallery](https://aasthaagrawa.github.io/aastha-portfolio/dataviz-examples) | [Critique and redesign](https://aasthaagrawa.github.io/aastha-portfolio/critique-by-design) | [Final project I](https://aasthaagrawa.github.io/aastha-portfolio/final-project-part-one) | [Final project II](https://aasthaagrawa.github.io/aastha-portfolio/final-project-part-two) | [Final project III](https://aasthaagrawa.github.io/aastha-portfolio/final-project-part-three)
|---|---|---|---|

# Final Project Part III: When Campus AI Hits Its Limits

## The final data story

**[Read the published Shorthand story: When Campus AI Hits Its Limits](https://carnegiemellon.shorthandstories.com/when-campus-ai-hits-its-limits/index.html)**

[Project repository](https://github.com/AasthaAgrawa/aastha-portfolio)  
[Original Tableau prototype](https://public.tableau.com/app/profile/aastha.agrawal/viz/WhenCampusAIHitsItsLimits/Dashboard1)

My project asks where CMU Computing Services should look more closely when requests to AI models hit usage limits. Across 30 days of simulated request logs, 4,124 of 202,650 requests hit limits, approximately 2.0%. Within two selected periods, the figure was 130 of 307 requests, approximately 42.3%. The story moves from that contrast to the individual groups, dates and hours behind it, then asks what a campus support team should investigate next.

The monthly figure covers all recorded groups. The selected periods cover one Gemini project and one OpenAI organization. To establish whether each period was unusual within its own group, I compared it with the same hours on other dates for that group. The story does not rank the providers' overall reliability or establish that an actual CMU service experienced an outage.

## Changes made since Part II

The biggest change was turning the charts into a story that a reader could follow. Part II contained the evidence and the reasons for choosing each chart, but the feedback showed that the connection between sections was difficult to see. I assembled the final story in Shorthand, with transitions that explain what each new view adds: the monthly figure establishes scale, the bars compare selected periods with their baselines, and the hourly charts reveal timing and duration. The closing sections connect those observations to an investigation and recovery process.

I also completed the statistical callout proposed in Part II. The opening now places about 2% across the month beside more than 40% within two selected periods. This gives the reader a question to follow before introducing the detailed charts. I retained the request counts and clarified the scope of each percentage so the contrast does not suggest that the groups or denominators are identical.

The second graduate student's feedback helped me strengthen the connection to students' work. I added documented examples from a CMU News article about instructors exploring AI in their teaching. The examples concern a Heinz course using a model trained on its curriculum and an engineering course exploring AI for data work. They provide a concrete reason to care about access while remaining separate from the simulated operational logs. I do not claim that the logged requests came from those courses or demonstrate an effect on student learning.

The working professional's earlier suggestion to show the hours of the increases had already led me to add the hourly charts in Part II. In the final story, those charts have a specific narrative purpose: they narrow the investigation to four hours in the selected Gemini project and three hours in the selected OpenAI organization. I also investigated whether documented daily reset timing provided a simple explanation. That check did not establish a cause, and the story identifies the application and limit details that would be needed to continue the investigation.

Finally, I made the recommendation more concrete. The story asks Computing Services to pilot hourly monitoring with an application owner, identify the limit involved, and check whether the application recovers. The conceptual outcomes diagram connects this recommendation to the reader's experience: the same recorded limit response might be followed by a successful retry or by a person still being unable to continue. Those are illustrative possibilities, not measured outcomes in the dataset.

## The audience

My primary audience remains CMU Computing Services and people responsible for campus applications that use AI model APIs. They need to know which group and time window deserve attention, what the available evidence establishes, and what additional information would help them choose a response. That is why I use explicit dates and hours, compare each group with its own baseline, and track both request counts and percentages. CMU's [AI Gateway documentation](https://www.cmu.edu/computing/services/ai/tools/ai-gateway/index.html) provides a relevant institutional connection: it describes a CMU-supported service with usage monitoring and team-level controls. It does not establish that the simulated incidents occurred in that service.

Students and instructors are a secondary audience. They help explain why service reliability matters, and they should be able to understand the main argument without knowing how model APIs work. I used plain language, a short opening contrast and familiar coursework examples to make the story accessible. The closing returns to the practical question of whether someone can continue their task after a request hits a limit.

One graduate student suggested changing the call to action to explain how students could avoid usage limits. I considered that direction but retained the institutional audience. The logs do not establish which student actions would prevent the limits. I addressed the concern by making the intended owner and action clearer, while showing how application recovery could benefit students.

The research informing these decisions consisted of informal conversations with two graduate students and one working professional, as documented in Part II. Their feedback is paraphrased and anonymous. They reviewed different stages of the work. I have not conducted the proposed follow-up testing or validated the recommendations with a campus AI operations specialist; that remains a useful next step.

The monitoring approach could also be useful at other campuses, but it would need their own application logs, usual traffic patterns and configured limits. The two simulated examples do not establish which hours would be problematic elsewhere.

## Final design decisions

| Element | Purpose in the story |
|---|---|
| Opening percentage callouts | Establish the central contrast quickly and encourage the reader to investigate the detail behind the monthly figure. |
| Paired horizontal bars | Compare each selected period with the same hours on other dates for the same group, using a shared percentage scale and direct labels. |
| Hourly line panels | Show the timing, duration and return toward lower percentages. Each point represents the hour beginning at its displayed time. |
| CMU coursework cards | Make the relevance of reliable access concrete using sourced classroom examples. |
| Conceptual outcomes diagram | Explain why a recorded limit response alone does not establish whether someone could continue. |
| Three recommendation cards | Present a clear sequence: identify the pattern, investigate the application, and check recovery. |

I used purple, pink and pale grey to create a consistent visual theme across Shorthand. The data charts retain orange for the selected periods or dates and blue for the comparison periods. Keeping those chart meanings consistent helps the reader follow the comparison. White chart backgrounds and direct labels separate the data from the surrounding page design.

Tableau supported the original analysis and visualizations. The final Shorthand story uses chart images and supporting graphics so the evidence is visible as the reader scrolls; the original interactive Tableau prototype is linked above. Each visual has a particular job, and the narrative explains why the next view is needed. The intended progression is visible in the published story, rather than only in descriptions of the proposed storyboard.

## Final thoughts

The main lesson for me was that choosing an appropriate chart is only part of telling a story. My early work could show that a percentage was unusually high, but the reader still needed to understand what period it described, why it mattered and who could act on it. Building the Shorthand version made me think about those connections between the visuals.

I also learned to distinguish an observed request outcome from the experience behind it. A request hitting a limit does not identify a person, explain the cause or show how long a task was interrupted. That changed the recommendation: the next step is to investigate the affected application and measure recovery, rather than assume a particular fix. With more time, I would test whether campus support staff find the proposed monitoring useful and whether student readers can explain the distinction between the simulated evidence and the illustrative consequences.

## References and asset credits

- **Operational data:** CMU Computing Services, Student IronViz competition. Simulated OpenAI and Gemini request logs covering October 1–30, 2026. [Dataset file 1](https://drive.google.com/file/d/19BlpeZmw1tmELZqJ6Tm9F3_pE355-5qE/view) and [dataset file 2](https://drive.google.com/file/d/1Tq9YxzoQ-S1XHzWFCK5LqWkKBSRUYHwP/view). The organizers confirmed that the data could be reused and shared publicly.
- **Campus teaching context:** Sheedy, Caroline. “CMU Examines How AI Tools Are Reshaping Learning for Both Teachers and Students.” CMU News, April 3, 2025. [Article](https://www.cmu.edu/news/stories/archives/2025/april/cmu-examines-how-ai-tools-are-reshaping-learning-for-both-teachers-and-students).
- **Campus service context:** Carnegie Mellon University Computing Services. “AI Gateway.” Accessed December 3, 2026. [Service description](https://www.cmu.edu/computing/services/ai/tools/ai-gateway/index.html).
- **Campus team controls:** Carnegie Mellon University Computing Services. “Team Management in the AI Gateway (Owners Only).” Accessed December 3, 2026. [Owner guidance](https://www.cmu.edu/computing/services/ai/tools/ai-gateway/how-to/owners.html).
- **Gemini limits and daily reset documentation:** Google. “Rate limits.” Gemini Developer API documentation. Accessed December 3, 2026. [Documentation](https://aistudio.google.com/docs/rate-limits).
- **OpenAI limits and retry guidance:** OpenAI. “Rate limits.” OpenAI API documentation. Accessed December 3, 2026. [Documentation](https://developers.openai.com/api/docs/guides/rate-limits).
- **Cover artwork:** Google DeepMind, illustration by Wes Cockx for the Visualising AI project, Pexels photo 18069697, August 21, 2023. [Original artwork](https://www.pexels.com/photo/an-artist-s-illustration-of-artificial-intelligence-ai-this-illustration-depicts-language-models-which-generate-text-it-was-created-by-wes-cockx-as-part-of-the-visualising-ai-project-l-18069697/). Used under the [Pexels license](https://www.pexels.com/license/); the cover retains its creator credit.
- **Charts and supporting graphics:** Original Tableau charts and analysis by Aastha Agrawal. ChatGPT assisted with the production of the percentage callouts, coursework cards, conceptual outcomes diagram and recommendation illustrations using Python. The comparison bar chart was reformatted using Python from the reported request counts. Conceptual illustrations are labeled and do not represent measured user outcomes.

## Acknowledgements

This project builds on my individual IronViz submission. The class project extends that work through narrative development, external context, the feedback documented in Part II, and a more specific recommendation. The feedback participants are described anonymously; their comments are paraphrases of the conversations I reported.

## AI acknowledgement

I used ChatGPT to help organize and edit the narrative and produce supporting graphics with Python. ChatGPT also helped organize the submission materials and the Part III reflection. The data analysis originated in my Tableau work. The supporting illustrations and contextual examples are distinguished from measured results. The questions proposed for future testing were developed after the initial feedback conversations and were not used to conduct them.

[Return to the portfolio](https://aasthaagrawa.github.io/aastha-portfolio/)
