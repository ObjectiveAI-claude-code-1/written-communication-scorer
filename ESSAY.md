# Written Communication Scorer: An Essay on Evaluating YC Application Quality

## Introduction

Y Combinator applications represent one of the most consequential forms of written communication in the startup ecosystem. In a few hundred words spread across multiple fields, founders must convey the essence of their vision, demonstrate their capability to execute, and convince experienced partners that they are worth betting on. The stakes are high: a successful application can unlock funding, mentorship, and a network that accelerates a company's trajectory by years.

This function—the Written Communication Scorer—exists to evaluate the quality of that written communication. Not the idea itself, not the market opportunity, not the team's credentials, but specifically: how well does the applicant communicate in writing? This is a distinct and measurable quality, one that correlates with clarity of thought, ability to persuade, and the discipline required to express complex ideas simply.

The function takes concatenated written responses from a YC application and returns a score from 0 to 1, where 0 represents poor written communication and 1 represents exceptional communication quality. It evaluates four fundamental dimensions: Clarity of Thought, Appropriate Length, Originality of Expression, and Internal Consistency.

## Why Written Communication Matters for Startups

Before examining each dimension in detail, it's worth understanding why written communication quality is a signal worth measuring for startup founders.

Founders spend enormous amounts of time communicating: with investors, customers, employees, partners, and the press. The ability to write clearly is not a luxury—it is infrastructure. A founder who cannot explain their product in writing will struggle to write compelling marketing copy, clear product documentation, persuasive investor updates, and effective job postings. Written communication is a multiplier on everything a company does.

Moreover, writing is thinking made visible. Muddy writing almost always reflects muddy thinking. When an applicant writes in vague abstractions, uses buzzwords as load-bearing walls, or buries their point in qualifications, it usually means they haven't yet crystallized what they're actually building and why. Conversely, when someone writes with precision and economy, it typically reflects genuine understanding.

YC partners have noted repeatedly that the best applications tend to be short and specific. They avoid jargon. They make concrete claims. They sound like a person talking, not a press release or an academic paper. The Written Communication Scorer attempts to quantify these qualities.

---

## Dimension 1: Clarity of Thought

**What It Measures**

Clarity of thought is the foundation of effective communication. This dimension evaluates whether the applicant expresses ideas with precision, logical structure, and economy. Can the reader immediately understand what the applicant means? Does each sentence move the argument forward? Is the language precise enough that it could only mean one thing?

**Precision of Language**

Precision means using words that capture exactly what you mean—no more, no less. Imprecise writing uses words that gesture at meaning without pinning it down. Consider the difference between:

- "We're building a platform that leverages AI to optimize workflows" (imprecise)
- "We're building software that automatically schedules factory maintenance based on sensor data" (precise)

The first sentence could describe almost anything. The second could only describe one thing. Precision is not about using technical jargon—in fact, jargon often masks imprecision. Precision is about specificity: naming the thing, describing the mechanism, stating the outcome.

Imprecise writing includes:
- Buzzwords used without definition ("leverage," "optimize," "synergy," "disrupt")
- Abstract nouns doing the work of concrete descriptions ("solutions," "innovations," "platforms")
- Vague quantifiers ("significant," "substantial," "many")
- Passive constructions that hide who does what ("mistakes were made")

Precise writing includes:
- Concrete nouns and specific verbs
- Numbers when relevant ("50% reduction," "3 months," "10,000 users")
- Named examples instead of categories
- Active voice that clarifies agency

**Logical Structure**

Good writing has a discernible structure. The reader can follow the argument from premise to conclusion. Ideas connect to each other through clear logical relationships: cause and effect, problem and solution, claim and evidence.

Poor logical structure manifests as:
- Paragraphs that wander from topic to topic
- Claims that appear without connection to what came before
- Missing logical steps that the reader must infer
- Conclusions that don't follow from the stated premises

Strong logical structure shows as:
- Ideas building on each other in sequence
- Clear transitions that signal logical relationships
- Evidence that directly supports claims
- Conclusions that feel inevitable given what preceded them

**Economy of Expression**

Economy means saying what needs to be said and nothing more. It's not about brevity for its own sake—some ideas require extensive development. Economy is about the absence of waste: no redundant phrases, no unnecessary qualifications, no words that don't earn their place.

Wasteful writing includes:
- Redundant phrases ("in order to" instead of "to")
- Filler expressions ("I think that," "it should be noted that")
- Repetition of ideas already stated
- Excessive hedging that weakens rather than qualifies
- Adjectives and adverbs that add emphasis without information

Economical writing includes:
- Sentences that could not be shorter without losing meaning
- Ideas stated once, clearly
- Qualifications that genuinely add nuance
- Every word carrying weight

**Scoring Clarity of Thought**

HIGH clarity applications read like a conversation with a smart person who has thought deeply about their subject. You understand immediately what they're building, for whom, and why it matters. The argument flows naturally. Nothing feels wasted.

LOW clarity applications leave you confused about what the company actually does. They use abstract language that could apply to many companies. They wander from point to point without clear logical connection. They use many words to say little.

---

## Dimension 2: Appropriate Length

**What It Measures**

This dimension evaluates whether the application uses space well: every sentence adds value, nothing is repeated unnecessarily, and the response feels complete without padding. This is distinct from simple word count—a long response can be appropriately long if every word earns its place, and a short response can be too short if it leaves essential information unstated.

**Every Sentence Adds Value**

In an application with limited space, every sentence must justify its existence. A sentence adds value if removing it would mean losing something the reader needs to know. A sentence wastes space if it restates what's already been said, if it makes a point that doesn't advance the argument, or if it could be combined with another sentence without loss.

Sentences that add value:
- Introduce new information
- Provide evidence for claims
- Explain mechanisms or causation
- Offer specific examples
- Answer questions the reader is likely to have

Sentences that waste space:
- Restate the previous sentence in different words
- Make points tangential to the main argument
- Qualify claims beyond what's necessary
- Add emphasis without information
- State things the reader already knows

**No Repetition**

Repetition in a short application is a serious problem. It suggests either that the writer didn't edit carefully, or that they don't have enough substance to fill the space without recycling ideas. Repetition can be obvious (saying the same thing twice) or subtle (making the same point with different examples when one would suffice).

Problematic repetition includes:
- Restating the company description in multiple fields
- Circling back to the same selling point repeatedly
- Using different words to make the same argument
- Providing multiple examples when one strong example would be better

Acceptable repetition includes:
- Referring back to earlier points to build upon them
- Restating key terms that are necessary for context
- Deliberate emphasis of a crucial point (rare in short applications)

**Feels Complete Without Padding**

The ideal application says everything it needs to say and then stops. It doesn't pad out responses to reach some imagined minimum length, but it also doesn't leave obvious questions unanswered. Completeness is about substance coverage, not word count.

Signs of padding:
- Generic claims that don't apply specifically to this company
- Unnecessary background or context
- Excessive qualification or hedge words
- Throat-clearing introductions before getting to the point
- Platitudes about the importance of the problem

Signs of incompleteness:
- Missing explanation of the business model
- Vague description of the product
- No evidence for claims about traction or capability
- Questions raised but not addressed

**Scoring Appropriate Length**

HIGH scores go to applications where you finish reading and feel you know everything relevant without having been told anything unnecessary. The response feels dense with information. Nothing could be cut without loss, and nothing feels missing.

LOW scores go to applications that feel padded, repetitive, or incomplete. You either wade through redundancy and filler, or you finish with obvious questions unanswered. The relationship between words used and information conveyed is poor.

---

## Dimension 3: Originality of Expression

**What It Measures**

Originality of expression evaluates whether the applicant writes with a distinctive voice, uses specific facts rather than vague claims, and avoids the clichés and templates that make applications blur together. This dimension is about authenticity and specificity—does this sound like a real person describing their real experience, or does it sound like a template filled in with generic phrases?

**Specific Facts Rather Than Vague Claims**

The most powerful tool for original expression is specificity. When an applicant states specific facts—numbers, names, dates, concrete details—they demonstrate that they have real experience and aren't just constructing a narrative. Specific facts are hard to fake and hard to template.

Vague claims:
- "We've talked to a lot of customers who love the product"
- "We have significant traction"
- "I've been working in this space for years"
- "The team has relevant experience"

Specific facts:
- "We interviewed 47 restaurant owners in Chicago; 31 said they'd pay $200/month"
- "We have 2,300 monthly active users, up from 400 three months ago"
- "I spent six years as a logistics manager at UPS, where I saw this problem daily"
- "My cofounder built the fraud detection system at Stripe that blocked $2B in fraud"

Specificity serves multiple purposes: it proves claims, it makes the application memorable, and it signals that the applicant is dealing with reality rather than abstraction.

**Personal Voice**

Applications that read like press releases or corporate websites fail to communicate who the founders actually are. Personal voice means the writing sounds like a human being speaking—with opinions, personality, and authentic perspective.

Generic voice:
- "We are passionate about solving this problem"
- "Our innovative solution leverages cutting-edge technology"
- "We believe in building a world-class team"

Personal voice:
- "I've been angry about this problem since I worked at my dad's hardware store"
- "We tried the obvious thing first and it completely failed. Here's what we learned."
- "My cofounder and I argue about everything except this: the product has to be simpler"

Personal voice doesn't mean being casual or unprofessional. It means letting your actual perspective, experience, and character come through rather than hiding behind corporate abstractions.

**Novel Analogies and Explanations**

When explaining complex ideas, original thinkers find new ways to make them clear. They use analogies drawn from their own experience, metaphors that illuminate, and framings that make the reader see something familiar in a new way. Template-followers use the analogies they've seen others use.

Clichéd explanations:
- "We're the Uber of X"
- "It's like Airbnb but for Y"
- "We're building a platform that..."

Original explanations:
- Drawing on a specific analogy from personal experience
- Explaining the mechanism in concrete terms
- Using a fresh metaphor that illuminates the concept
- Describing the user's experience in vivid detail

**Avoidance of Clichés**

Startup clichés are everywhere in applications. They've become so common that they've lost meaning—they're noise rather than signal. When an applicant uses these phrases, they blend into the undifferentiated mass of other applications.

Common clichés to avoid:
- "Disrupt/disrupting/disruption"
- "Revolutionary/game-changing/transformative"
- "Passionate about..."
- "Leverage our expertise to..."
- "Democratize/democratizing"
- "World-class team"
- "Best-in-class"
- "End-to-end solution"
- "Seamless experience"
- "Scalable platform"
- "Data-driven insights"
- "Synergies"

The problem with clichés isn't that they're false—sometimes a solution really is transformative. The problem is that they're so overused that they've lost persuasive power. An applicant who avoids clichés and finds fresh ways to express similar ideas stands out.

**Scoring Originality of Expression**

HIGH scores go to applications that are memorable. They sound like a specific person describing a specific experience. They use concrete facts rather than claims. When they explain their idea, they find fresh ways to make it clear. You finish reading and feel you've encountered a real person with real experience.

LOW scores go to applications that could have been written by anyone. They use the standard startup vocabulary. They make claims without evidence. They describe the product in abstract terms that could apply to many companies. Nothing distinguishes them from the template.

---

## Dimension 4: Internal Consistency

**What It Measures**

Internal consistency evaluates whether the application presents a unified vision, maintains a consistent voice across all fields, and avoids contradictions. A consistent application feels like it was written by one person (or a unified team) with a clear understanding of what they're building. An inconsistent application raises questions about whether the team is aligned or whether the vision is clear.

**Consistent Voice Across Fields**

Different fields in an application are often written at different times or by different team members. The best applications maintain a consistent voice throughout—similar tone, similar level of formality, similar approach to explanation. Inconsistent voice is jarring and suggests disorganization.

Signs of inconsistent voice:
- Some fields use formal language while others are casual
- Different fields use different terminology for the same thing
- The quality of writing varies dramatically between sections
- Different fields seem to describe different companies

Signs of consistent voice:
- Uniform tone throughout
- Consistent terminology and vocabulary
- Even quality across sections
- Each field feels like a continuation of a unified narrative

**Consistent Vision**

The application should tell one story. The problem description should set up the solution. The solution should explain the traction. The traction should support the market opportunity. When these elements don't align, it suggests the team either hasn't unified their story or is adapting their pitch opportunistically.

Inconsistent vision:
- The problem described doesn't match the solution being offered
- The target customer changes between fields
- The competitive positioning contradicts the product description
- Claims about traction don't match the described business model

Consistent vision:
- Each field builds on and reinforces the others
- The problem, solution, and traction form a coherent narrative
- Target customers and use cases are consistent throughout
- All claims support a single, unified story

**No Contradictions**

Outright contradictions are the most serious consistency failures. If an application says the product is consumer-focused in one place and B2B-focused in another, or claims both bootstrap profitability and aggressive venture-scale growth without acknowledging the tension, something is wrong. Contradictions suggest unclear thinking or hasty editing.

Types of contradictions to detect:
- Claims about target customer that conflict
- Revenue model statements that don't align
- Team descriptions that vary in important details
- Market size claims inconsistent with positioning
- Traction numbers that don't match between fields

**Scoring Internal Consistency**

HIGH scores go to applications that tell one coherent story. Voice is consistent throughout. Vision is unified—every field reinforces the same narrative. There are no contradictions, and the reader finishes with a clear, singular understanding of what the company is.

LOW scores go to applications that feel fragmented. Different fields seem to describe different companies. The voice shifts between formal and casual, detailed and vague. There are outright contradictions, or claims that don't align. The reader finishes confused about what the company actually is.

---

## The Philosophy of the Function

This function embodies a specific philosophy about written communication and its relationship to startup success.

**Communication as Signal**

The function treats written communication as a signal of deeper qualities. Clarity of thought signals clear thinking. Economy signals discipline. Originality signals authentic experience. Consistency signals unified vision. These aren't mere stylistic preferences—they're proxies for qualities that matter in building companies.

**Form as Content**

How something is said reveals as much as what is said. An applicant who writes clearly about a mediocre idea often demonstrates more capability than one who writes muddily about a great idea. The function evaluates form because form is substance—it reveals how the applicant thinks, not just what they think.

**Specificity as Evidence**

The function rewards specificity because specific claims are hard to fake. Anyone can claim to have talked to customers; not everyone can name how many, where, and what they said. Specificity is a form of evidence, and evidence is what separates the real from the aspirational.

**Authenticity Over Template**

Many applicants try to reverse-engineer what YC wants to hear. This produces applications that sound alike—full of the same phrases, the same claims, the same structure. The function rewards originality because originality signals authentic experience and genuine thinking rather than template-following.

---

## Conclusion

The Written Communication Scorer evaluates YC applications across four dimensions that together capture the quality of written communication: Clarity of Thought (precision, logic, economy), Appropriate Length (density, no repetition, completeness), Originality of Expression (specificity, voice, novelty, avoidance of cliché), and Internal Consistency (voice, vision, no contradictions).

Each dimension probes a different aspect of communication quality, and together they provide a comprehensive assessment of how well an applicant writes. This is not a measure of the idea's quality or the team's qualifications—it is a measure of their ability to communicate in writing, a skill that will serve them throughout their journey as founders.

The function returns a scalar score from 0 to 1, where high scores indicate exceptional written communication and low scores indicate poor communication. By evaluating each dimension through binary HIGH/LOW assessments and combining the probability scores, the function provides a nuanced measure of overall writing quality.

In a world where attention is scarce and applications are numerous, the ability to communicate clearly, economically, originally, and consistently is itself a form of competitive advantage. This function measures that advantage.
