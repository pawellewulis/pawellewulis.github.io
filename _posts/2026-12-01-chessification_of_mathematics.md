---

layout: post

title: "Chessification of mathematics"

---

<figure style="max-width: 800px; margin: 1.5em auto; text-align: right;">
  <img src="/assets/img/chessification/the_turk_3.png"
       alt="Pollsters vs Polymarket"
       style="width: 100%; display: block;">
  <figcaption style="font-size: 0.8em; color: #000;">
    Antoni Uniechowski, <em>Napoleon Playing Chess Against the Mechanical Turk</em> (1956)
  </figcaption>
</figure>

In early September of 2026, it was announced by OpenAI that their internal model solved a problem related to singularities of the Navier–Stokes equations. Before seriously reflecting on the consequences, I wanted to feel the weight of the moment for a bit. As an emotional creature, I decided to make it more dramatic and put on *"Twilight of the Gods"* by Bathory, a piece I liked a lot during my more turbulent teenage years. 

It was also, I believe, the first time anyone from outside of mathematics asked me about any of the Millennium Problems that are not the Riemann hypothesis:

<div style="margin: 1.5em 2em; font-style: italic;">
  <p>
    Hey! I've heard about some big math thing. Navier&ndash;Stokes, right?
  </p>
</div>

A short period of hesitation within the community followed: "Was that a fluke?", "We've already had the program of Córdoba and Martínez-Zoroa, so maybe we weren't that far anyway?", and, of course, the most controversial "Aren't the labs trained on ideas provided by mathematicians during their conversations?"

A few weeks later, an avalanche of numerous powerful results obtained either by AI or an AI-human collaboration was bestowed upon us. The saga culminated in a proof of the Riemann hypothesis that instantly became a symbol of what mathematics is about in 2026. Constantinople has fallen.

Of course, what is happening to mathematics has inspired a lot of pound-shop philosophy on my part. I am no expert in machine learning, so take all my deliberations with a pile of salt.


# Closed feedback loops

As I understand it, the machines tackling the hardest math puzzles are not purely LLM-based anymore. These major achievements were possible because of reinforcement learning aimed directly at mathematics as another ingredient (see for example *"DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning"* by Guo, Yang, Zhang, *et al.*).

In general, there are several domains where we can establish a closed environment for a machine to be trained, trained, and trained again until it reaches mastery in a given area. What we need at a minimum is a well-defined goal, a way to assess if an attempt is successful, and a closed feedback loop. The diagram below summarizes it: 

<figure style="max-width: 400px; margin: 0 auto; text-align: center;">
  <img src="/assets/img/chessification/feedback_triangle.png"
       alt=""
       style="width: 100%;">
</figure>

Some notable examples involving neural networks could be:

- **Chess/Go**: Play a game. $\Longrightarrow$ Did you win? $\Longrightarrow$ Modify the network accordingly.
- **Coding**: Write a snippet executing some task. $\Longrightarrow$ Does it compile? $\Longrightarrow$ Modify.
- **Mathematics**: Write a proof. $\Longrightarrow$ Lean verified? $\Longrightarrow$ You know the drill...

Recent events seem to reinforce (no pun intended) the notion that in well-defined abstract domains there is no fundamental barrier preventing a trained machine from eventually reaching very strong performance. In a way, mathematics has become a victim of its own precision.

<!-- Whether similar RL/LLM combo extends well to areas 

It's yet to be demonstrated that a similar RL/LLM combo extends well to other areas like those involving interacting with the physical world. Entering this rabbit hole is way too much for a single blog post, though. -->

<!-- TODO! -->
<!-- # Noisy environments

In a way, mathematics became the victim of its purity. A proof is correct or not; no extra friction. A general intuition is that the more noise we add, the lower the achievable ceiling is. For example, computers are so strong at the game of Go these days, because the perfect information paired with the lack of randomness allows them to exploit more structure. Achieving a very high level at poker or StarCraft II was still within reach, but much harder (in fact, under fair conditions computers have never reached undoubtedly superhuman level at SC2).

Another example is market analysis. In Season 3 of Westworld, a superintelligent system Rehoboam was capable of not only predicting the market moves but also shaping them at will.

<div style="margin: 1.5em 2em; font-style: italic;">
  <p style="margin: 0.3em 0;">DEMPSEY: Which number is it? Low or high?</p>
  <p style="margin: 0.3em 0;">SERAC: Which one do you want?</p>
</div>

The key obstacle standing between a machine capable of solving Millennium Prize Problems and making a gorillion dollars via trading is the fact that, unlike mathematics, markets are not static. Profitable signals come and go and are very noisy. Of course, AI-based strategies are very much "a thing" and have a lot of potential, but achieving the level of a crystal ball firmly belongs to science fiction. 

We could also cover the necessity of interacting with the physical world to progress in many areas such as biology or experimental physics, but entering this rabbit hole is way too much for a single blog post. -->

<!-- The presence of noise makes pure mathematics surprisingly more vulnerable to AI domination than trading, which 

- Gathering data and performing tests is slow and/or expensive (biology, physics).
- The environment might not be static (market analysis).
- The criteria of success are not precisely defined (art, humanities). -->

<!-- It's yet to be demonstrated that the LLM/RL combo inevitably extends to other disciplines.  -->

<!-- It's yet to be demonstrated that a similar approach works equally well if a problem involves interacting with the physical world, but it's not the point of this post, so I'm not going to enter this rabbit hole. -->

<!-- The key resulting question is which scenario is true:

1) The RL/LLM combo can be extended even to domains where verifying if an attempt is succesful is hard, not clearly defined, time consuming, or all of these at once.  -->


# Game tree of mathematics? 

I've noticed that in recent months some mathematicians have been looking for wisdom in the world of chess. It's already been almost 30 years since the victory of Deep Blue over Garry Kasparov, so surely chess players know a thing or two about coexisting with machines being good at something. Now, since a mathematical equivalent of Stockfish or KataGo has appeared, another discipline joins the party. 

I fully admit that a few years ago I was on the wrong side of history and I didn't quite believe that making AI very strong at mathematics would be possible in any foreseeable future. There was a concrete reason for that, though. Board games like chess or Go have a well-defined game tree. At any point, you can consider all the possible moves, all the answers to these moves, and so on. Mathematics... just doesn't work like that (does it?), it seemed too "wide" to me. Would we be able to navigate such a gigantic tree? It could look somewhat like this:

<figure style="max-width: 500px; margin: 0 auto; text-align: center;">
  <img src="/assets/img/chessification/gametree.png"
       alt=""
       style="width: 100%;">
</figure>

Such a tree is not even present explicitly, so my intuition whispered that exploiting it would be a fantasy (by the way, the current models most probably do far more than just that). At any step, there is a plethora of silly approaches that lead nowhere. And we haven't even touched on the fact that choosing good paths strongly depends on what type of problem we study. The "rules" of the game of mathematics themselves vary. 

Anyway, at the very least, most of these issues now seem to be conquered, so apparently the "width" of mathematics has never been an obstacle as fundamental as I thought. The guys speculating about automated proof search since the 1950s were right.



# Convex hull of accumulated knowledge

The related claim is that AI excels at combining the existing tools and frameworks in an extremely clever way. Of course, many now dismiss such a view as a way to 'cope' with reality and seem convinced that machines will soon be able to go beyond just that (or perhaps already did, depending on how strictly we understand "theory building"). We're left with the following questions:

- Will LLMs be able to create coherent and fully fledged mathematical theories?

- Does an LLM **need** mathematical theories to make progress? In other words, could it hypothetically derive all these very clever solutions starting with nothing more than the basic axioms of mathematics? 

I reckon that yet another chess analogy may fit here: if problem solving is akin to tactics, then theory building resembles strategy. In other words, proving a theorem is a very specific "aim for the head" kind of task, while theories are about establishing firm foundations for future attempts. Identifying meaningful definitions and relationships between notions can result in, say, a 100-page proof being reduced to a significantly shorter one.

Are mathematical theories intermediate constructs, the same way openings, fianchettos, or pawn structures are in chess? 

Regardless of what the answers to these questions are, the uncanny ability of LLMs to combine the existing tools suggests that our accumulated mathematical knowledge might have been strongly star-shaped.  

<figure style="max-width: 800px; margin: 0 auto; text-align: center;">
  <img src="/assets/img/chessification/convex_hull.png"
      alt=""
      style="width: 100%; max-width: 500px; display: block; margin: 0 auto;">
  <figcaption style="font-size: 0.8em; color: #000;">
    The green area represents the part of mathematics that we have known.
    To cover what's blue we don't need to establish any novel tools.
    The limiting factor is, of course, that it's hard to master many
    existing branches at the same time, which is required to get there.
  </figcaption>
</figure>
<div style="height: 0.5em;"></div>

A natural consequence would be that after a flood of proofs, a drought could follow (**if** the models need to rely on the existing mathematical theories). It's just a hypothetical scenario, though, and I'm not brave enough to claim that it will happen. If I did, there is a decent chance that you will laugh at me in 2027.



# Where there's hopium, there's copium

In March 2016, AlphaGo won a match against Lee Sedol 4–1, demonstrating to the world the capabilities of reinforcement learning. "What's next? RTS games? Robotics? Mathematics? Stock market?... Everything?" It's slightly less known that another generation ot this engine, called AlphaGo Zero (not based on any human games = hence "Zero"), was trained soon afterward and obliterated 100–0 the version that defeated Lee Sedol. 

The modern engines are far beyond even AlphaGo Zero. This year, KataGo reached over 14000 Elo on its internal rating scale (what does it even mean at this point?!). How can a slow human mind stand a chance against this?

In 2022, it was discovered that a strategy called the cyclic attack catches KataGo off-guard. Kellin Pelrine, a strong non-professional player, later used this idea and won a match against the engine 14–1. "Whatever, a bug, we can fix that quickly": yeah, they tried. Many times. People were still finding new exploits. For more info, take a look at *"Can Go AIs be adversarially robust?"* by Tseng, McLean, Pelrine, Wang, and Gleave.

What about tackling KataGo without any "trickery"? A few months ago, Shin Jin-seo challenged the machine with a 2-stone handicap and won 2–1, a feat considered impossible by some. The pro also expressed willingness to push further.

What moral does this story bring to mathematicians? Perhaps too early to tell, but personally I'd like a scenario where machines can bleed too.


<!-- 
<hr>
<div style="height: 1.0em;"></div>


I wrote this post inspired by conversations with Tomasz Odrzygóźdź and Piotr Pakosz. Thanks, lads! -->