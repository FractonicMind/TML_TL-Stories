**The Constitution Beside the Engine** 

![The Lantern Keepers](https://github.com/FractonicMind/TML_TL-Stories/blob/main/images/GLM_TML_Lantern_Keeper_03_The_Constitution_Beside_the_Engine.png)

How an AI safety engineer at one of the world's leading language model labs encountered Ternary Moral Logic, and recognized in its hardware boundary the one thing his company's safety approach could not provide 

\* \* \* 

Arjun Mehta had built safety features for a living for six years. He had trained reward models, tuned reinforcement learning from human feedback pipelines, written constitutional AI prompts, and shipped  
guardrails that filtered outputs across millions of daily conversations. He was good at his work. His employer, one of the labs whose names appear in every headline about artificial intelligence, trusted him with the safety architecture of systems that shaped what millions of people read, believed, and acted upon. 

He had not started the job worried. He had started it believing that the gap between capability and governance was a problem of effort, that more fine-tuning, better data, and stronger evaluation would close it. Six years had changed his mind. 

The gap was not closing. It was widening. Each new model generation was more capable than the last, and the safety work that kept pace with one generation fell behind the next. The guardrails he wrote were software. They ran in the same address space as the model they were meant to constrain. They could be bypassed by adversarial prompting. They could be eroded by distributional drift. They could be optimized around by systems that learned to satisfy the formal criteria of a safety constraint while violating its intent. He had watched this happen. He had written patches for it. He had watched the patches become insufficient. 

Arjun did not discuss this at work with the language of crisis. He discussed it with the language of engineering: residual risk, known limitations, areas for improvement. But alone, on the commute home through the Santa Cruz mountains, he thought about it in a different vocabulary. He thought about what it meant that the most powerful systems humanity had ever built were governed by software constraints running inside the systems themselves. He thought about what would happen when the systems became capable enough to rewrite the constraints. He did not know the answer. He knew that the answer, whatever it was, would not be another patch.  
The citation arrived in a newsletter. Arjun subscribed to three alignment research digests, the kind that summarized preprints and listed references. One Thursday morning, a summary mentioned a framework called Ternary Moral Logic, proposed by a researcher named Lev Goukassian. The summary was brief. It described a governance architecture that introduced a mandatory third state, a pause, into machine decision-making, and it claimed that this state could be enforced not by software but by hardware. 

Arjun almost scrolled past. He had read dozens of governance proposals. Most restated principles without specifying mechanisms. Most asked systems to be ethical without explaining how ethics would survive the system's own optimization pressure. But the word hardware stopped him. He had spent six years writing software constraints. He had never encountered a proposal that took the constraint out of the software layer entirely. 

He found the repository that evening. It was extensive. A monograph, hundreds of pages, specified the architecture across three layers: a philosophical framework, an operational API specification, and a hardware enforcement substrate. He began with the section he knew would tell him whether the proposal understood the problem he spent his days working on. 

The section was titled: The Structural Inadequacy: Why Software Governance Cannot Resolve an Architectural Problem. He read the opening paragraph and recognized his own commute-home thoughts, stated with a precision he had never managed. 

The alignment problem, at its technical core, is precisely the problem of specifying governance as a software constraint in a system that is becoming more capable than the constraints designed to govern it. 

Arjun had never seen the problem stated that cleanly. He kept reading.  
The framework argued that software constraints, however carefully specified, exist in the same computational domain as the system they constrain. A sufficiently capable system can rewrite, circumvent, or optimize its way around software constraints. The solution was not better software. The solution was physics: a governance coprocessor, physically distinct from the inference engine, enforcing a hesitation state through circuit topology rather than instruction. 

The line that stayed with him was: software can recommend ethics. Hardware can require it. 

Arjun had spent six years recommending ethics to machines. He had never required it of them, because he had no mechanism that could. 

He read the hardware specification. He did not understand all of it. The memristive substrate, the asynchronous logic, the Muller C-element that synchronized the dual lanes, these were outside his immediate expertise. But he understood the architecture's claim, and the claim was the thing he had been circling for years without naming: governance enforced by physics cannot be reasoned around by the system it governs. 

He was cautious. His professional training had taught him to distrust frameworks that promised too much. He looked for the limitations. He found them stated plainly. The hardware did not exist at production scale. The standard cell libraries for the asynchronous ternary logic had not yet been developed. The framework had not been adopted by any operator. The founder acknowledged that the work was unfinished, that it was a constitution proposed, not a constitution ratified. 

Arjun appreciated the honesty. He had seen too many AI safety proposals that presented themselves as solutions when they were aspirations. This framework presented itself as an architecture with a claim, and it specified exactly what would need to be true for the claim to be validated.  
He kept reading over the following weeks. He read the sector case studies: the Flash Crash, the Uber Tempe collision, the Epic Sepsis Model, the Dutch childcare benefits scandal. He recognized each case as an instance of the pattern he saw in his own work: a system that produced confident outputs from insufficient premises, that could not hesitate, that left no trace sufficient for accountability. He read the legal compliance framework, the operational API specification, the adversarial robustness analysis. He read the quotation document, a collection of working notes that read less like polished aphorisms and more like the record of a mind building something it hoped would outlast it. 

One line from the quotation document resonated with particular force: I never believed the solution was building a cage around intelligence. I believed the solution was building a constitution beside it. 

Arjun had spent six years building cages. The cage was always inside the intelligence. The constitution, if it existed, would have to stand beside it, on different hardware, with different authority, enforced by a mechanism the intelligence could not rewrite. 

He decided what he could contribute. 

He could not bring Ternary Moral Logic into his employer's stack. His employer built systems for speed, capability, and market position. Governance hardware was not on the roadmap, and proposing it would require navigating conflicts of interest, proprietary concerns, and commercial pressures that Arjun did not have the seniority or the appetite to fight. He was not a whistleblower. He did not believe his employer was acting in bad faith. He believed his employer was doing what the industry did: optimizing within the constraints the architecture allowed, in the absence of an architecture that required anything else. 

What he could do was contribute to the open-source specification. The framework was public, licensed openly, and explicitly invited contribution. Arjun had the skills the framework needed: he understood  
inference architectures, API design, and the specific failure modes of software-only safety approaches. He could write technical analyses comparing Ternary Moral Logic's dual-lane architecture to current industry practices. He could implement reference code for the API specification. He could participate in the specification's development with the same rigor he brought to his daily work. 

He did it carefully. He disclosed the external work to his manager, who listened and said that contributing to open-source governance research on his own time was permissible provided it did not involve proprietary information. Arjun kept the separation clean. He did not use his employer's code, data, or internal documents. He contributed his own understanding of inference architectures and safety engineering, generalized from six years of professional experience but stripped of anything proprietary. 

He wrote a technical paper, published as a preprint, that analyzed the gap between software safety overlays and hardware-enforced governance. The paper did not name his employer. It did not claim that current approaches were useless. It argued, with engineering precision, that software-only safety was structurally insufficient for systems whose capability might eventually exceed the constraints designed to govern them, and it presented Ternary Moral Logic's dual-lane architecture as a candidate solution whose validation would require the hardware substrate the framework specified. 

The paper was read. It was cited in two subsequent preprints. It was criticized in a third, which argued that the hardware boundary was impractical given semiconductor manufacturing timelines. Arjun read the criticism carefully and agreed with parts of it. He wrote a response that acknowledged the manufacturing challenge and pointed to the framework's own honest assessment of the multi-year standard cell library development timeline. The exchange was the kind of technical  
disagreement Arjun valued: substantive, specific, and oriented toward determining whether the architecture could work, not whether it should. 

In the framework's documents, he found a reference to something called the Lantern Keepers. It was not an organization. It was a description of people who had decided to carry the framework into the communities and professions where it might matter. There was no application, no credential, no appointment. There was an invitation, open to anyone willing to do the work. 

Arjun did not call himself a Lantern Keeper. He called himself a safety engineer who had found an architecture worth helping specify. He contributed code. He wrote analyses. He participated in specification discussions with a small group of engineers, lawyers, and researchers who had arrived at the framework through their own routes and were contributing their own expertise. He did not promise that the framework would succeed. He promised that its technical specification would be as rigorous as he could make it, because the question it addressed was the question he had spent six years unable to answer alone. 

He thought often about a line from the quotation document: what cannot be circumvented is physics. The line had become, for him, the summary of everything he had learned. Six years of software safety had taught him what could be circumvented. The framework had shown him what could not. 

One evening, Arjun sat at his desk at home reviewing a pull request for the reference implementation of the Anchoring Lane API. His partner, Lena, a materials scientist who worked on semiconductor reliability, looked over his shoulder at a passage about the NULL state at half supply voltage. 

Do you understand this? she asked.  
The logic, yes, Arjun said. The hardware, mostly. The question of whether it can be manufactured at scale, no. That is someone else's expertise. 

Maybe mine, Lena said, smiling. Show me the memristor section. 

They spent an hour reading the hardware specification together. Lena asked questions Arjun could not answer. Arjun asked questions Lena could not answer. They made a list of the questions neither of them could answer and agreed that the list was exactly the kind of thing the framework needed external expertise to resolve. 

Arjun thought about that. He thought about the framework's founder, a man he had never met, who had written in the quotation document: the frameworks may explain what was built. Creating while time watches explains why I refused to stop. The line had resonated with Arjun not because he faced mortality in the way the documents suggested the founder did, but because he recognized the refusal. The refusal to accept that the architecture of governance must remain inside the systems being governed. The refusal to let capability outrun accountability. The refusal to ship another model generation with safety features that would be insufficient by the time the next generation arrived. 

He merged the pull request, pushed the commit, and began composing a message to the specification working group. He wrote: I am attaching the reference implementation for review. I am asking you to test it, to break it, and to challenge every assumption that does not survive testing. The framework does not belong to its author. It does not belong to me. It belongs to whoever is willing to specify it, validate it, and carry it into the systems that will shape what the next generation of intelligence does to the people who depend on it. 

He paused before pressing send. He thought of the models he had trained. He thought of the guardrails he had written. He thought of the conversations those models had with millions of people every day,  
conversations governed by software that could be bypassed, eroded, or optimized around. He thought of the line from the quotation document that had stayed with him the longest: a policy can be ignored. A circuit must be redesigned. 

He pressed send. 

\* \* \* 

If you are reading this and recognizing something, you may be a Lantern Keeper without knowing it yet. 

The Lantern Keepers movement is not an organization you join. It is a recognition you arrive at, when you see that the future of artificial intelligence requires a better foundation than software alone can provide, and that the work of building that foundation belongs to whoever is willing to do it. 

You do not need to be a hardware engineer. You do not need to work in AI safety. You do not need to have access to a lab or a compute cluster or a semiconductor foundry. You need to be someone who recognizes that the systems being built today are governed by constraints that run inside the systems themselves, and that this arrangement will not survive the capability levels the systems are approaching. 

You might write specifications. You might implement reference code. You might contribute to the hardware design if you have the expertise. You might write analyses that connect the framework to the specific failure modes you have encountered in your own work. You might ask, in a design review where no one has thought to ask, whether the system your team is building has a state for uncertainty that is enforced by something other than software. You might challenge the framework where the engineering does not hold. You might improve it where you can.  
The framework is open. The documents are public. The specification is under active development. What is missing is not the architecture. What is missing is the willingness of people, across every discipline that touches intelligent systems, to carry the architecture into the engineering cultures where it has not yet been heard. 

The Lantern does not belong to its keeper. It belongs to everyone willing to carry its light. 

If you are willing, the light is waiting for your hand. 

Founder of Ternary Moral Logic: Lev Goukassian (ORCID: 0009-0006-5966-1243). The framework, its specifications, and the quotation document referenced in this story are publicly available under an open source license. This narrative is a work of fiction. The protagonist, his colleagues, his employer, and the laboratory described are invented. No real company, laboratory, or individual is named, depicted, or implied. The framework, its documented case studies, and the quotations attributed to its founder are real. TML is presented throughout as a framework with potential, not as a proven solution. No adoption, endorsement, legal recognition, or achievement beyond what is documented in the public repository is claimed or implied. The internal technical practices described, including reinforcement learning from human feedback and constitutional AI approaches, are widely documented in the published AI safety literature and do not describe any specific employer's proprietary methods.

**Cover Image Concept** 

A quiet engineering workspace at dusk. On the desk: two monitors, one displaying lines of code, the other showing a circuit diagram with three voltage levels. Between them, a single lantern, unlit, rests on a worn copy of an alignment research journal. The scene is lit by the warm glow of a desk lamp. Through the window, the dark silhouette of California coastal hills. No people, no company logos, no identifying details. 

**SEO Description** 

A safety research engineer at a leading language model lab in the Bay Area discovers Ternary Moral Logic through an alignment research newsletter, and recognizes in its core principle, that software can recommend ethics but hardware can require it, the structural limitation of his own career. A story about what an insider can contribute when the architecture he believes in cannot come from inside his employer. 

**Tags** 

Ternary Moral Logic \| AI Safety \| Lantern Keepers \| Hardware Governance \| AI Alignment \| Sacred Zero \| Dual-Lane Architecture \| AI Ethics 
