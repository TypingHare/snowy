# AGI

> I had a good talk with my friend Andrew Hsu this afternoon. However, I didn't do a good job of answering the two questions he raised because of my broken English. In this post, I'll explain my thoughts more fully.

## Question 1

"Why do we still need to write readable code, given that AI has taken over programming?"

I think the most obvious issue with this question is the assumption that natural languages are undoubtedly easier to understand than programming languages. This assumption is treated as gospel among diehard AI fans, especially those who haven't mastered any programming languages. In some specific fields, such as machine learning and frontend (UI) development, boilerplate code accounts for almost the entire implementation. It is reasonable for developers in these fields to believe that learning programming and reading code are no longer meaningful. However, such a belief does not hold for systems filled with business logic and critical decisions.

Robert Frost, a famous American poet, said that "Poetry is what gets lost in translation." As someone who is trilingual (if you count Mandarin and Cantonese as different languages), I love finding expressions that are difficult to translate accurately into other languages and challenging myself to find their closest counterparts. I treasure these expressions the way a little girl carefully collects and stores brightly colored seashells.

I often think of a programming language as a way to express my imagination, rather than a tedious tool for implementing something in exchange for compensation. Every language has its pros and cons, and programming languages are no exception when compared with natural languages. Below is an example I came up with the other day when I was going number two on campus, given that I prefer to deal with this hassle in an empty restroom.

"In Mudd Hall, I start on the fourth floor (campus level) and check the men's restrooms floor by floor. If I find someone in a restroom, I leave and go up one floor. Mudd Hall has 19 stories."

The underlying logic of the prose above can be neatly represented in Java:

```java
for (int i = 4; i < 19; ++i) {
    if (muddHall.floors[i].maleRestroom.person > 0)
        continue;
    dealWithTheHassle();
}
```

Java is one of the languages I'm most comfortable with, and I swear I can understand the logic much faster by reading the code than by reading the prose.

In the industry, source code and prose (including comments and documentation) play different roles in different circumstances. The inherent tolerance for ambiguity in natural languages often makes it easier to summarize a complicated object or an intricate system. Programming languages, however, require you to specify every step of the implementation rigorously and carefully. To me, natural languages sketch the outline, while programming languages fill in the details. Their differences in characteristics and functions make them complementary and refute the claim that one must inevitably replace the other.

The ability to encapsulate meaning in natural language, such as using an idiom to condense a fable or associating a word with a meme, is also common in programming languages. If the abstractions in a codebase perfectly match human linguistic habits, we consider that codebase highly readable. AI (or SI, if you are a fan of Donald Trump) still struggles to write readable code because it has trouble recognizing what types of code humans may find hard to understand. Human developers often add a long comment to a code snippet they spent a lot of time on, but GPT-based AI may just treat it as "another normal sequence of statements." Such discrepancy in perception results in GPT-based AI's weakness in code organization.

I know most people treat code as an asset rather than a form of art, and I can't be bothered to tell others about the elegance and beauty of programming. In practical terms, the benefits of using natural languages to fully understand a system diminish as the system grows, while the benefits of using programming languages can follow the opposite trend. I believe striking a balance between the two types of languages can maximize our learning efficiency.

## Question 2

"Will AGI eventually become a reality?"

In Andrew's opinion, AGI cannot be achieved because a programmed model can never develop emotions of its own.

I made a prediction when I was in high school after placing first on a biology exam focused primarily on neuroscience. If you are a materialist, you should believe that it is matter, not the soul or anything unmeasurable, that gives rise to consciousness. Matter, along with the structures and mechanisms through which it is organized, can be fully duplicated and reproduced. The argument is simple, and the conclusion is concise:

"For something to come into existence, its existence must be possible within this universe. Therefore, in theory, it can be recreated through the same processes that originally brought it into existence. In conclusion, anything that exists must be possible to duplicate."

This includes the inconceivably complicated mechanism that gives rise to human consciousness. Hence, I've long believed that we humans will eventually create AGI, as long as we don't bring about our own destruction first. However, I don't think GPT-based models, the main character in this hype cycle, can get us there, after carefully examining how it works.  

But when we talk about artificial intelligence, we don't always mean GPT or, more broadly, transformers based on the attention mechanism. There are some interesting alternatives, such as spiking neural networks (SNNs) and Mamba, that don't get as much attention as transformers because of their lower accuracy.

But let's think more wildly. Suppose we want a model called a "spawner", denoted by $S$, that takes a string (in essence, a sequence of elements drawn from an enumerable set) called a genome and produces another model called "human", denoted by $H$. For simplicity, assume $H$ takes an input and produces a response. Let $\theta$ and $\phi$ denote the parameters of $S$ and $H$, respectively.

$$
S_\theta(g) = H_\phi,
$$

where $g$ is the genome. Our objective is to make $H_\phi$ as human-like as possible, meaning that it can generate something we classify as emotions. To achieve that, we inevitably need to introduce a time dimension, as all internal emotional states need to be updated at short intervals. In my opinion, what makes the model hard to train is that these dynamic emotional states are difficult to measure and track and are largely nondeterministic.

In addition, training a model that generates another model seems overly whimsical at the moment. I'm still trying to figure out whether a model, which can be represented as a sequence of instructions from a computer's perspective, can also be represented as a finite-dimensional vector. Furthermore, can such a model be trained in polynomial time? My intuition tells me the answer to both questions is no.

Because I'm not yet well versed in machine learning, especially modern models such as GNNs and multimodal models, I cannot describe the proposed model in more detail. Everything here is based on my gut feeling.

However, $S_\theta$ must exist, given the existence of the central dogma of molecular biology (which describes how genetic information is transcribed into RNA and translated into proteins) and the complex mechanisms of protein interactions. Exploring this may take us a considerable amount of time, and GPT-based AI is unlikely to accelerate this process dramatically, as the growth of biological data is capped by the pace of scientific research.