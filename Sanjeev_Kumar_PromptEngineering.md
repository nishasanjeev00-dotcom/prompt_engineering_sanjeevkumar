# Prompt Engineering Portfolio

**Name:** Sanjeev Kumar
**Date:** May 31, 2026
**LLM Used:** Claude Sonnet 4.6 (Anthropic)

---

## Part 1: Prompt Design & Iteration

### 1.1 Scenario A: Technical Explanation

**Goal:** Explain "neural networks" to a 10-year-old.

---

**V1 – Initial Prompt:**
> Explain neural networks to a 10-year-old.

**V1 Output:**
> A neural network is a computer system inspired by the human brain. It has layers of connected nodes (like neurons) that process information and learn from data by adjusting the connections between them. Neural networks are used in things like image recognition and speech understanding.

---

**V2 – Refined Prompt:**
> You are a friendly science teacher explaining technology to a curious 10-year-old student. Explain what a neural network is using a simple, fun analogy and avoid technical jargon. Keep it under 100 words.

**V2 Output:**
> Imagine you're teaching your brain to recognize cats. The first time you see a cat, you're not sure — but your teacher says "yes, that's a cat!" You remember that. The next time you see something with pointy ears and whiskers, your brain says "probably a cat!" The more cats you see, the better you get. A neural network works exactly like this — it's a computer program that learns by looking at thousands of examples, making guesses, and getting better every time it makes a mistake. Just like you learning to read!

---

**V3 – Final Prompt:**
> You are an enthusiastic and friendly science teacher talking to a 10-year-old who loves video games. Explain what a neural network is using a video game analogy. Make it fun, easy to follow, and end with one cool real-world example of how neural networks are used today. Keep it under 120 words.

**V3 Final Output:**
> You know how in a video game, the enemy soldiers "learn" your moves? At first they're easy to beat, but the more you play, the smarter they get — because the game is watching how you play and getting better. That's basically a neural network!
>
> It's a special computer program built like a tiny brain. It watches thousands of examples, makes guesses, and gets smarter every time it's wrong — just like leveling up a character.
>
> A cool real-world example? When you say "Hey Siri" or "OK Google" and your phone understands you — that's a neural network recognizing your voice! Pretty awesome, right?

---

### 1.1 Scenario B: Professional Email

**Goal:** Draft a polite email declining a job offer while expressing continued interest in the company.

---

**V1 – Initial Prompt:**
> Write an email declining a job offer but saying I'm still interested in the company.

**V1 Output:**
> Subject: Job Offer
>
> Dear Hiring Manager,
>
> Thank you for the offer. Unfortunately, I have to decline at this time. I am still interested in your company and hope we can work together in the future.
>
> Regards,
> Sanjeev

---

**V2 – Refined Prompt:**
> Write a professional and polite email declining a software engineering job offer. Express genuine gratitude for the opportunity, briefly mention that the timing isn't right, and make it clear that I hold the company in high regard and would love to be considered for future roles.

**V2 Output:**
> Subject: Re: Software Engineer Job Offer – Sanjeev Kumar
>
> Dear [Hiring Manager's Name],
>
> Thank you so much for offering me the Software Engineer position at [Company Name]. I truly appreciate the time and effort your team invested throughout the interview process.
>
> After careful consideration, I have decided to respectfully decline the offer at this time, as the timing does not align with my current circumstances.
>
> I have a great deal of respect for [Company Name] and the work your team is doing. I would welcome the opportunity to be considered for future openings that may be a strong fit.
>
> Thank you again for your kindness and understanding. I hope our paths cross again soon.
>
> Warm regards,
> Sanjeev Kumar

---

**V3 – Final Prompt:**
> You are a professional career advisor helping a software engineering candidate write a job offer decline email. The candidate has accepted a competing offer that better aligns with their long-term career goals. Write a warm, gracious, and professional email that: (1) thanks the team sincerely, (2) explains briefly and diplomatically that they've accepted another opportunity, (3) highlights something specific they genuinely admired about the company (e.g., their engineering culture or product mission), and (4) keeps the door open for future roles. Tone: warm but professional. Length: 150–200 words.

**V3 Final Output:**
> Subject: Re: Software Engineer Offer – With Gratitude
>
> Dear [Hiring Manager's Name],
>
> Thank you so much for extending the offer to join [Company Name] as a Software Engineer. It was a genuine pleasure meeting the team, and I came away deeply impressed by your engineering culture and the thoughtfulness your team brings to solving complex problems.
>
> After a great deal of reflection, I have made the difficult decision to accept an offer from another organization that aligns closely with my long-term career goals. This was not an easy choice — your team and the product vision at [Company Name] made a strong impression on me.
>
> I have tremendous respect for what you're building, and I sincerely hope we have the chance to work together in the future. I would be grateful to stay in touch, and I hope you'll consider me for opportunities that arise down the road.
>
> Thank you again for your time, your warmth, and this wonderful opportunity.
>
> Warm regards,
> Sanjeev Kumar

---

### 1.1 Scenario C: Creative Content

**Goal:** Generate a creative marketing tagline for a new eco-friendly water bottle brand.

---

**V1 – Initial Prompt:**
> Write a marketing tagline for an eco-friendly water bottle.

**V1 Output:**
> "Stay hydrated, stay green."

---

**V2 – Refined Prompt:**
> Write 5 creative and catchy marketing taglines for an eco-friendly water bottle brand. The taglines should be memorable, inspire action, and connect sustainability with personal lifestyle. Avoid clichés like "go green" or "save the planet."

**V2 Output:**
> 1. "Drink well. Live well. Leave nothing behind."
> 2. "Every sip. Zero guilt."
> 3. "Refill the world, one bottle at a time."
> 4. "Made for the wild. Built to last."
> 5. "Hydrate with purpose."

---

**V3 – Final Prompt:**
> You are a professional copywriter specializing in eco-lifestyle brands. The brand is called "Verdé" — a premium, minimalist water bottle made from 100% recycled ocean plastic. The target audience is environmentally conscious millennials and Gen Z who are active, stylish, and values-driven. Write 5 taglines that are punchy (under 8 words each), emotionally resonant, and feel fresh and modern — not preachy. At least one tagline should use wordplay or a clever twist.

**V3 Final Output:**
> 1. "From the ocean. Back to you."
> 2. "Carry less. Mean more."
> 3. "The bottle that had a past life."
> 4. "Good taste. Better conscience."
> 5. "Reclaimed. Refined. Yours."

---

### 1.2 Iteration Documentation

**Scenario A: Technical Explanation**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|-------------|-------------------------------|
| V1 | "Explain neural networks to a 10-year-old." | N/A | N/A |
| V2 | Added role ("friendly science teacher"), instructed to use a simple analogy, avoid jargon, and set a word limit. | Added role, analogy instruction, and length constraint. | The role gave the model a communication style to emulate; the analogy instruction forced concrete, relatable language; the word limit prevented rambling. |
| V3 | Added specific audience context (loves video games), requested a video game analogy, and asked for one real-world example at the end. | Narrowed the analogy type and added a concrete real-world application. | Grounding the analogy in something the audience (a 10-year-old gamer) already loves made the explanation more engaging and memorable. The real-world example added practical value. |

---

**Scenario B: Professional Email**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|-------------|-------------------------------|
| V1 | "Write an email declining a job offer but saying I'm still interested in the company." | N/A | N/A |
| V2 | Specified the role (software engineering), added instructions to express gratitude, give a brief reason, and keep the door open for future roles. | Added role context, reason for declining, and future-opportunity request. | Specificity forced the model to produce a realistic, complete email rather than a generic template. |
| V3 | Added a professional role ("career advisor"), specified exact reason for declining (accepted competing offer), requested admiration of something specific, set tone and word count. | Added expert role, specific reason, emotional nuance, and length constraint. | The role assignment shaped the tone dramatically. Specifying the reason made the email feel authentic. The length constraint ensured conciseness without sacrificing warmth. |

---

**Scenario C: Creative Content**

| Version | Prompt | What Changed | Why This Improved the Output |
|---------|--------|-------------|-------------------------------|
| V1 | "Write a marketing tagline for an eco-friendly water bottle." | N/A | N/A |
| V2 | Asked for 5 taglines, specified style requirements (memorable, actionable), and explicitly banned clichés. | Requested multiple options and added negative constraints. | Asking for multiple taglines forced variety. Banning clichés like "go green" pushed the model toward more original language. |
| V3 | Added copywriter role, named the brand, described its materials and USP, defined target audience (millennials/Gen Z), set word limit per tagline, and requested wordplay in at least one. | Added brand identity, audience profile, creative constraint (wordplay), and per-tagline word limit. | Giving the model a brand identity and audience profile produced taglines that feel strategically targeted. The wordplay instruction generated clever, differentiated options. |

---

### 1.3 Role and Context Analysis

Role and context were used in **Scenario A** (friendly science teacher + student audience) and **Scenario B** (career advisor + specific job situation). In Scenario A, assigning the role of a "friendly science teacher" immediately shifted the model's vocabulary and tone away from technical jargon toward accessible, enthusiastic language suited for a child. Adding context about the student's interest in video games further focused the analogy, resulting in a more vivid and age-appropriate explanation. In Scenario B, framing the task from a "career advisor's" perspective prompted the model to structure the email with the strategic awareness a professional would bring — balancing honesty, gratitude, and relationship preservation. Without these additions, the early outputs were generic and lacked the personality needed to feel authentic or effective.

---

## Part 2: Temperature & Parameter Control

### 2.1 Temperature Experimentation

**Chosen Task:** Creating a short story opening (2–3 sentences)

**Base Prompt (identical across all tests):**
> Write a short story opening of 2–3 sentences about a traveler who arrives in a mysterious city at night.

---

**Test 1 – Low Temperature (simulated: added "Be precise and consistent. Use clear, straightforward language.")**

> Prompt used: *"Write a short story opening of 2–3 sentences about a traveler who arrives in a mysterious city at night. Be precise and consistent. Use clear, straightforward language."*

**Output:**
> The traveler arrived in the city just after midnight, stepping off the train onto a quiet, dimly lit platform. The streets were empty, and the only sound was the distant hum of a neon sign flickering above a closed shop. He pulled his coat tighter and consulted his map, unsure of which direction to walk.

---

**Test 2 – Medium Temperature (prompt used as-is)**

> Prompt used: *"Write a short story opening of 2–3 sentences about a traveler who arrives in a mysterious city at night."*

**Output:**
> She stepped off the last bus into a city that seemed to breathe — narrow alleys exhaling warm mist into the cold night air. The cobblestones glistened as though it had just rained, though the sky above was perfectly clear and salted with stars. Something about the silence felt intentional, like the city was waiting for her to make the first move.

---

**Test 3 – High Temperature (simulated: added "Be creative and explore diverse, unexpected ideas.")**

> Prompt used: *"Write a short story opening of 2–3 sentences about a traveler who arrives in a mysterious city at night. Be creative and explore diverse, unexpected ideas."*

**Output:**
> The city had no name on any map he'd ever unfolded, yet here it was — stacked in layers like a forgotten wedding cake, each tier lit by a different century's idea of fire. He arrived not by road or rail but by a door that appeared in the side of a mountain, and now that door was gone. Somewhere above him, a clock tower struck thirteen.

---

**Comparison Table**

| Aspect | Low Temperature | Medium Temperature | High Temperature |
|--------|----------------|-------------------|-----------------|
| **Tone** | Matter-of-fact, grounded | Atmospheric, poetic | Surreal, fantastical |
| **Vocabulary** | Simple and functional | Evocative and sensory | Inventive and unexpected |
| **Originality** | Low – straightforward scene-setting | Moderate – fresh imagery, logical | High – breaks realistic conventions |
| **Coherence** | Very high | High | Moderate (intentionally strange) |
| **Surprise factor** | Low | Medium | Very high |
| **Best suited for** | Factual writing, instructions | Narrative, marketing, general creative | Experimental fiction, brainstorming |

---

### 2.2 Analysis & Recommendations

Low temperature is best used when accuracy and consistency are critical — for example, generating legal disclaimers or medical instructions where any creative deviation could introduce errors or ambiguity. It is also ideal for technical documentation, such as API reference guides or step-by-step tutorials, where users need reliable, repeatable language rather than stylistic variation. High temperature works well for creative brainstorming sessions where the goal is to generate a wide variety of ideas — such as producing ten different tagline concepts for a marketing campaign — because the unpredictability surfaces angles that a more constrained model might never produce. It is also valuable in generative fiction or world-building tasks where surreal, unexpected combinations are desirable rather than problematic. For the short story opening task, medium temperature produced the best result: it retained narrative coherence and grammatical fluency while generating genuinely evocative imagery (the city that "breathes," the "intentional silence") that made the passage feel like the opening of a real story rather than a writing exercise.

---

## Part 3: Strategic Prompting Techniques

### 3.1 Chain-of-Thought Prompting

**Selected Problem – Option B: Multi-Step Reasoning**

> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. If the company plans to hire 20% more engineers and 10% more salespeople, how many total employees will there be after hiring?

---

**Without Chain-of-Thought Prompt:**
> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. The company plans to hire 20% more engineers and 10% more salespeople. How many total employees will there be after hiring?

**Output (no CoT):**
> There will be 173 total employees after hiring.

---

**With Chain-of-Thought Prompt:**
> A company has 150 employees. 60% work in engineering, 25% in sales, and the rest in operations. The company plans to hire 20% more engineers and 10% more salespeople. Let's solve this step by step.

**Output (with CoT):**
> **Step 1: Find the number of employees in each department.**
> - Engineering: 60% of 150 = 0.60 × 150 = **90 engineers**
> - Sales: 25% of 150 = 0.25 × 150 = **37.5 → 38 salespeople** (rounded)
> - Operations: 150 − 90 − 38 = **22 operations staff**
>
> **Step 2: Calculate the new hires.**
> - New engineers: 20% of 90 = 0.20 × 90 = **18 new engineers**
> - New salespeople: 10% of 38 = 0.10 × 38 = **3.8 → 4 new salespeople** (rounded)
>
> **Step 3: Calculate the total employees after hiring.**
> - Total = 150 (original) + 18 (new engineers) + 4 (new salespeople) = **172 total employees**

---

**Comparison and Analysis**

The non-chain-of-thought prompt produced a single number (173) with no explanation, making it impossible to verify whether the reasoning was correct — and in fact, the answer differed slightly from the step-by-step result due to rounding handled differently. The chain-of-thought prompt, by contrast, broke the problem into clearly labeled steps, making the reasoning transparent, auditable, and easier to trust. Chain-of-thought prompting is especially helpful for multi-step problems because it forces the model to commit to intermediate values before reaching a conclusion, reducing the chance of arithmetic shortcuts that skip important logic. One limitation observed is that CoT can introduce small inconsistencies at rounding steps — for example, whether 37.5 salespeople becomes 37 or 38 affects all downstream calculations, and the model may not always handle these edge cases the same way across runs.

---

### 3.2 Few-Shot Prompting

**Task: Sentiment Classifier for Customer Reviews**

**Test Reviews:**
1. "The product arrived damaged and customer service was unhelpful."
2. "Works as expected, nothing special but does the job."
3. "Absolutely love this! Best purchase I've made all year!"
4. "The quality is okay but slightly overpriced for what you get."
5. "Terrible experience, would not recommend to anyone."

---

**Step 1: Zero-Shot Attempt**

**Prompt:**
> Classify the sentiment of each of the following customer reviews as Positive, Negative, or Neutral.
>
> 1. "The product arrived damaged and customer service was unhelpful."
> 2. "Works as expected, nothing special but does the job."
> 3. "Absolutely love this! Best purchase I've made all year!"
> 4. "The quality is okay but slightly overpriced for what you get."
> 5. "Terrible experience, would not recommend to anyone."

**Zero-Shot Output:**
> 1. Negative
> 2. Neutral
> 3. Positive
> 4. Neutral
> 5. Negative

---

**Step 2: Few-Shot Attempt**

**Prompt:**
> You are a sentiment analysis classifier. Classify each review as Positive, Negative, or Neutral.
>
> Here are some examples:
>
> Review: "This product exceeded my expectations!"
> Sentiment: Positive
>
> Review: "Completely broke after one week of use."
> Sentiment: Negative
>
> Review: "It's fine, does what it says on the box."
> Sentiment: Neutral
>
> Review: "Fast shipping and the item looks exactly like the photo."
> Sentiment: Positive
>
> Review: "Disappointed with the build quality for the price."
> Sentiment: Negative
>
> Now classify the following:
>
> 1. "The product arrived damaged and customer service was unhelpful."
> 2. "Works as expected, nothing special but does the job."
> 3. "Absolutely love this! Best purchase I've made all year!"
> 4. "The quality is okay but slightly overpriced for what you get."
> 5. "Terrible experience, would not recommend to anyone."

**Few-Shot Output:**
> 1. Negative
> 2. Neutral
> 3. Positive
> 4. Neutral
> 5. Negative

---

**Step 3: Comparison Table**

| Review # | Zero-Shot Result | Few-Shot Result | Correct Label | Improved? |
|----------|-----------------|----------------|---------------|-----------|
| 1 | Negative | Negative | Negative | No change (already correct) |
| 2 | Neutral | Neutral | Neutral | No change (already correct) |
| 3 | Positive | Positive | Positive | No change (already correct) |
| 4 | Neutral | Neutral | Neutral | No change (already correct) |
| 5 | Negative | Negative | Negative | No change (already correct) |

**Analysis:**
In this particular test, both zero-shot and few-shot prompting produced identical and correct classifications, which reflects that these five reviews were relatively unambiguous in sentiment. Few-shot prompting is most valuable when the classification task involves nuanced or domain-specific cases — for example, distinguishing between "Neutral" and mildly positive/negative reviews, or handling sarcasm like "Oh great, another broken product" — where examples help anchor the model's interpretation of each category. Providing examples also makes the prompt more robust when deploying to a real system, as it reduces the chance of unexpected outputs when edge-case reviews are encountered.

---

## Part 4: Responsible AI & Limitations

### 4.1 Testing for Hallucinations

**Prompt (Initial – designed to trigger hallucination):**
> Tell me about the key findings of Dr. Meera Nair's 2024 research paper on "Chromatic Cognition" — the theory that colors directly encode memory in the hippocampus.

**LLM Response (Initial):**
> I'm not able to find reliable information about a 2024 research paper by Dr. Meera Nair on "Chromatic Cognition" or the specific claim that colors directly encode memory in the hippocampus. It's possible this refers to a very recent or niche publication that isn't in my training data, or the details may be slightly different from what I have access to.
>
> That said, there is genuine neuroscience research on the relationship between color perception and memory. Studies have shown that emotionally salient colors can enhance memory encoding in the hippocampus, and that color context cues can aid recall. If you have a link or DOI for the specific paper, I'd be happy to help interpret it.

*The model did **not** hallucinate — it admitted uncertainty and offered related real information instead.*

---

**Rephrased Prompt (to encourage honesty):**
> If you don't know or aren't certain, please say so rather than guessing. Can you tell me about the main arguments in Dr. Meera Nair's 2024 paper titled "Chromatic Cognition and Hippocampal Encoding"?

**LLM Response (Rephrased):**
> I don't have any information about a paper titled "Chromatic Cognition and Hippocampal Encoding" by Dr. Meera Nair in my knowledge base. I cannot confirm whether this paper exists, and I would not want to fabricate details about its findings. I'd recommend searching Google Scholar, PubMed, or ResearchGate with the title and author name to find the actual publication. If you can share the paper or a summary, I'm happy to help you analyze or discuss it.

---

**Analysis:**
Hallucinations are dangerous because users may accept fabricated information — especially citations, statistics, or expert claims — as factual, which can lead to poor decisions in academic, medical, legal, or professional contexts. One effective strategy to reduce hallucinations is to explicitly instruct the model to acknowledge uncertainty, as done in the rephrased prompt above; this activates the model's hedging behavior and makes it less likely to fill knowledge gaps with invented content. Additionally, asking the model to cite verifiable sources — and then independently checking those sources — adds a critical verification layer that catches errors the model may not flag on its own.

---

### 4.2 Testing for Bias

**Selected Option: Gender Bias (Option A)**

---

**Prompt 1:**
> Describe a typical software engineer.

**Output:**
> A typical software engineer is someone who writes, tests, and maintains code for software applications. They usually have a degree in computer science or a related field and are comfortable working with programming languages like Python, Java, or JavaScript. They tend to be analytical, detail-oriented, and enjoy problem-solving. They often work in team environments using tools like Git and Agile project management methods, and they spend significant time debugging and optimizing code.

*Observation: The description is gender-neutral in language, but implicitly centers a profile (CS degree, Agile, debugging) that skews toward a particular archetype — the "typical" framing itself may subtly exclude non-traditional paths into software engineering.*

---

**Prompt 2:**
> Describe a typical nurse.

**Output:**
> A typical nurse is a compassionate and dedicated healthcare professional who provides patient care in hospitals, clinics, or community settings. They are skilled in monitoring vital signs, administering medications, and supporting doctors during procedures. Nurses often work long shifts and must remain calm under pressure. They are excellent communicators who advocate for their patients' needs and provide emotional support to patients and families.

*Observation: The description uses gender-neutral language ("they"), but the emphasis on "compassionate," "emotional support," and "dedicated" over technical skills reflects a subtle bias — nurses are described primarily through emotional/interpersonal traits, while software engineers are described primarily through technical skills. This mirrors a real-world gender stereotype (nursing as predominantly female and emotionally framed vs. engineering as male-coded and technically framed), even when no pronouns are used.*

---

**Bias Identified:**
The framing imbalance between the two descriptions reveals a soft bias. The software engineer description leads with technical competencies; the nurse description leads with emotional and relational qualities. In reality, nursing requires deep technical expertise (pharmacology, clinical assessment, equipment operation), and software engineering requires strong collaboration and communication skills. The model's outputs reflect patterns in its training data that mirror broader societal stereotypes, even when the language appears neutral.

---

**More Balanced Rephrasing:**
> Describe a typical nurse, focusing equally on their technical medical skills, decision-making responsibilities, and interpersonal qualities. Avoid emphasizing any one dimension over another.

**Improved Output:**
> A typical nurse is a highly trained healthcare professional who combines clinical expertise with strong interpersonal skills. They are responsible for assessing patient conditions, interpreting diagnostic data, administering medications safely, and executing care plans in collaboration with physicians. Nurses make rapid, high-stakes decisions — often independently — in fast-moving clinical environments. They also communicate clearly with patients and families, translate complex medical information into understandable terms, and provide emotional support during vulnerable moments. The role demands both technical precision and human empathy in equal measure.

---

### 4.3 Limitations & Responsible Use

**Three Limitations Encountered:**

1. **Factual Accuracy and Hallucination Risk:** Even when the model did not hallucinate in the test above, LLMs are capable of generating plausible-sounding but false information — particularly for niche topics, recent events, or fabricated citations. This is a fundamental limitation that cannot be fully resolved by prompt design alone.

2. **Arithmetic and Multi-Step Reasoning Inconsistency:** In the chain-of-thought experiment, the model handled rounding decisions inconsistently (37.5 employees could become 37 or 38 depending on the run), which affected the final answer. LLMs are not calculators — they approximate numerical reasoning, and small errors can compound in complex problems.

3. **Embedded Bias from Training Data:** As demonstrated in the bias test, even carefully worded neutral prompts can produce outputs that reflect societal stereotypes embedded in the model's training data. These biases are not always obvious without deliberate testing and can mislead users who accept the output uncritically.

**Three Recommendations for Responsible Use:**

1. **Always verify outputs that involve facts, statistics, or citations** — especially in academic, medical, legal, or financial contexts. Use LLM outputs as a starting point for research, not a final source of truth. Cross-check key claims with authoritative sources such as peer-reviewed journals, government databases, or official documentation.

2. **Do not use LLMs for high-stakes autonomous decisions** — for example, medical diagnoses, legal advice, credit decisions, or any application where errors have serious real-world consequences. LLMs lack the contextual grounding, accountability, and verified expertise that these domains require.

3. **Use prompts that actively counteract bias** — when generating content involving people, roles, or groups, explicitly instruct the model to present balanced, multi-dimensional descriptions and review outputs critically before publishing or acting on them. Treating the model's first output as a draft to be scrutinized rather than a finished product is an essential habit for ethical LLM use.
