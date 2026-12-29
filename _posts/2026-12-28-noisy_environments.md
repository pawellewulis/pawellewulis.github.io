---

layout: post

title: "Noisy environments"

---

<figure style="max-width: 800px; margin: 1.5em auto; text-align: right;">
  <img src="/assets/img/noisy_env/linke_autobus_2.png"
       alt="Pollsters vs Polymarket"
       style="width: 100%; display: block;">
  <figcaption style="font-size: 0.8em; color: #000;">
    Bronisław Wojciech Linke, <em>The Bus</em> (1959–1961)
  </figcaption>
</figure>

In my <a href="/2026/12/01/chessification_of_mathematics.html" target="_blank" rel="noopener noreferrer">previous post</a> I discussed the recent spectacular solutions of various mathematical problems produced by LLMs. The central claim there was that mathematics (as well as coding) is somewhat special, because we can form a closed feedback loop and apply techniques based on reinforcement learning (RL). 

Thinking in terms of **policy**, the standard next token prediction based approach is roughly given by:

$$ \pi_\theta( a \mid x_1, \dots, x_t) 
  = \mathbb{P}_\theta \bigg( \text{next token} = a \mid \text{previous tokens}=(x_1,\dots,x_t) \bigg), $$

where $\theta$ describes the current set of all the trainable parameters of an LLM. In plain English, a model chooses the next token according to assigned probabilities based on what the previous tokens were. To learn what is “probable”, a model needs to take a look at a breathtaking amount of human-written text and figure out statistical patterns.

Here comes the notion of **training objective**. We can tune the parameters $\theta$ until a model gets good at predicting the next token in samples of text never seen before. A good intuitive answer to the question: "How can an autocomplete engine actually learn anything?" is that sometimes the most efficient way to predict the next token is to actually understand the underlying structure. For example, take the sentence:

<div style="margin: 1.5em 2em; text-align: center;">
  Berlin is to Germany as Paris is to [?].
</div>

The simplest way to guess the last word is to actually possess the necessary understanding and knowledge.

# What 'bout mathematics?

Ok, but is predicting tokens enough to solve problems like the weak Birch and Swinnerton-Dyer conjecture? The proposed proof is almost 900 pages long, which is a lot of tokens. The accumulated errors should, in theory, render any attempt at writing such a proof hopeless, shouldn't they?

<figure style="max-width: 500px; margin: 1.5em auto; text-align: center;">
  <img src="/assets/img/noisy_env/parrot.png"
       alt="Parrot"
       style="width: 100%;">
  <figcaption style="font-size: 0.9em; color:  #000;">
    Source: Reddit (AI-generated)
  </figcaption>
</figure>

While the exact recipe for the cookie is hidden in the dungeons of AI labs, the general idea is not so secret. The key move is to change the training objective. In general, once we've got a reasonably strong LLM, we can stop rewarding a model for predicting the next token and instead start giving it points specifically for providing correct math proofs. Ask a model to solve some problem, check the proof, modify $\theta$ accordingly, rinse & repeat. Once you reach a certain power level, tackle a big problem and try an unfathomable number of possible approaches. Still, easier said than done; otherwise, it wouldn't take a major AI lab and a lot of money to get there.

Obtaining these very long proofs of extremely difficult problems could remain out of reach without automatic verification. The longer an argument gets, the more opportunities for silly errors to occur. Mathematics has this nice property that we have tools forcing models to stay on track. 


<!-- Start with easier problems first. Over time, once the model gets stronger, feed it with something more challenging. -->

<!-- Not much time has passed since then but it already seems that the question posed there about the machine's ability to generate new mathematical theories is now closer to be answered with a "Yes".  -->

<!-- Whether similar RL/LLM combo extends well to areas 

It's yet to be demonstrated that a similar RL/LLM combo extends well to other areas like those involving interacting with the physical world. Entering this rabbit hole is way too much for a single blog post, though. -->



# Heuristics and precision

<!-- A mathematical proof is correct or not; no extra friction. A general intuition is that the more noise we add, the lower the achievable ceiling is. For example, computers are so strong at the game of Go these days, because the perfect information paired with the lack of randomness allows them to exploit more structure. Achieving a very high level at poker or StarCraft II was still within reach, but much harder (in fact, under fair conditions computers have never reached undoubtedly superhuman level at SC2). -->

In Season 3 of Westworld, a superintelligent system called Rehoboam was capable of not only predicting market movements but also shaping them at will:

<div style="margin: 1.5em 2em; font-style: italic;">
  <p style="margin: 0.3em 0;">DEMPSEY: Which number is it? Low or high?</p>
  <p style="margin: 0.3em 0;">SERAC: Which one do you want?</p>
</div>

The key obstacle preventing us from turning a machine capable of solving Millennium Prize Problems into one matching Rehoboam and making a gorillion dollars via trading is the fact that, unlike mathematics, markets are not static. While $2 + 3 = 5$ forever and ever, detecting and exploiting profitable signals can't be reduced to theorem proving. There are many ingredients involved: modelling, statistics, economics, sociology, common sense, intuition, magic, etc. The line between true and false blurs.

An answer commonly heard is:

<div style="margin: 1.5em 2em; font-style: italic;">
  LLMs are just a few years old and they can already solve math problems like Riemann! Wait a bit longer and other disciplines will also be dominated eventually.
</div>

Well, perhaps they will. The point here is not to prove impossibility but to show that conquering other disciplines might not be as straightforward as many seem to believe. Currently known approaches are suitable for domains where precision and rigour matter the most. Achieving a similarly high level in environments ruled by loose heuristics is a different kind of challenge. 

To elaborate a bit, the challenge is twofold: data quantity/quality and goal quality. For instance, in mathematics there are ways to automatically generate problems for engines to solve and the goal is very clear: get a correct proof. Trading is the opposite:

- The relevant training data is sparse due to unstable market regimes.
- There is no obvious goal. While “make money, bro” might be a tempting proxy, it would instantly prompt a model to ignore tail risks and, for example, simply sell options like a maniac. Good ol’ Goodhart’s law strikes back.

Another example is theoretical physics, where clean and Lean-verified chains of arguments can turn out to be nothing more than clever symbol shuffling with no power to explain anything interesting about the world.

<!-- Of course, if the "winning conditions" are not well defined, one can simply go for proxies. 
TODO: Goodheart's law! -->

<!-- One can't Lean-verify everything. -->


# Can we Lean-verify everything?

Let's finish the post with a table summarizing the key general obstacles posed by various disciplines. We consider a few examples and try to gauge how abundant the data available for training is and whether the process of verifing a proposed answer is easy. These two conditions are necessary to close the feedback loop that RL likes a lot. 

<!-- The color should roughly describe how inexpensive and susceptible to automation a process is. The general guideline is: green – we can automate the process; yellow – we can accomplish the goal, but not automate the process; red – there are some fundamental roadblocks. -->


<table style="width:100%; table-layout:fixed;">

  <colgroup>
    <col style="width:33%;">
    <col style="width:33%;">
    <col style="width:33%;">
  </colgroup>

  <thead>
    <tr>
      <th>Discipline</th>
      <th align="center">Abundant Training Data</th>
      <th align="center">Cheap Verification</th>
    </tr>
  </thead>
 <tbody>
  <tr>
    <td>Chess/Go</td>
    <td align="center" style="background-color:#d9ead3;">Yes, just play another game.</td>
    <td align="center" style="background-color:#d9ead3;">If you win, you win.</td>
  </tr>

  <tr>
    <td>Mathematics</td>
    <td align="center" style="background-color:#d9ead3;">Quite subtle, but there are ways to automatically generate problems (e.g. AlphaGeometry).</td>
    <td align="center" style="background-color:#d9ead3;">Lean or other formal verification tools.</td>
  </tr>

  <tr>
    <td>Theoretical Physics</td>
    <td align="center" style="background-color:#d9ead3;">If you can reduce a problem to mathematics, you're good.*</td>
    <td align="center" style="background-color:#fff2cc;">Many good theories; far fewer decisive experiments.</td>
  </tr>

  <tr>
    <td>Clinical Trials</td>
    <td align="center" style="background-color:#fff2cc;">Hard to get many human participants.</td>
    <td align="center" style="background-color:#fff2cc;">Slow and expensive.</td>
  </tr>

  <tr>
    <td>Trading</td>
    <td align="center" style="background-color:#f4cccc;;"> Market regimes change quickly, so relevant data is scarce.</td>
    <td align="center" style="background-color:#fff2cc;">If you make money, kudos to you. Pretty hard to exclude dumb luck, though.</td>
  </tr>

  <tr>
    <td>Geopolitics</td>
    <td align="center" style="background-color:#f4cccc;">Existing data is both very scarce and very noisy.</td>
    <td align="center" style="background-color:#f4cccc;">Very hard to measure the impact of any decision.</td>
  </tr>
</tbody>
  <tfoot>
    <tr>
      <td colspan="3">
        <small><sup>*</sup> Otherwise, it gets yellow or even red. </small>
      </td>
    </tr>
  </tfoot>
</table>


It's worth noting that there are parts of physics, biology, or chemistry that *can* be reduced to mathematics, massive calculations, and/or pattern matching. In these cases, the current models should, in principle, be able to provide a major advantage. 

Otherwise, the RL-based techniques are not necessarily enough to achieve strong performance. This could explain why a machine may consider a Millennium Prize Problem easier to solve than an average consulting project.


<!-- Otherwise, RL loses its closed-loop advantage and can’t easily push far beyond noisy human preferences and what’s already in the training data. -->



<!-- For example, achieving a very high level at StarCraft II by an RL-trained model was still within reach, but much harder than at Go (in fact, under fair conditions computers have never reached an undoubtedly superhuman level at this game). -->


<!-- We could also cover the necessity of interacting with the physical world to progress in many areas such as biology or experimental physics, but entering this rabbit hole is way too much for a single blog post.

The presence of noise makes pure mathematics surprisingly more vulnerable to AI domination than trading, which 

- Gathering data and performing tests is slow and/or expensive (biology, physics).
- The environment might not be static (market analysis).
- The criteria of success are not precisely defined (art, humanities).

It's yet to be demonstrated that the LLM/RL combo inevitably extends to other disciplines. 

It's yet to be demonstrated that a similar approach works equally well if a problem involves interacting with the physical world, but it's not the point of this post, so I'm not going to enter this rabbit hole.

The key resulting question is which scenario is true:

1) The RL/LLM combo can be extended even to domains where verifying if an attempt is succesful is hard, not clearly defined, time consuming, or all of these at once. -->


<!-- 
<hr>
<div style="height: 1.0em;"></div>


I wrote this post inspired by conversations with Tomasz Odrzygóźdź and Piotr Pakosz. Thanks, lads! -->