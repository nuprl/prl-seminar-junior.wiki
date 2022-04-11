Mondays 
@ 2:00–3:00pm 
in [Olek's Zoom](https://zoom.us/my/olekgierczak)

## Materials

We are continuing through [PLFA](https://plfa.github.io/). Similar to last semester, we will aim to alternate weeks between interactively reading through a chapter and doing exercises. We hope to have a leader for each exercise session to run through the problems.

## Useful Keybindings Not Mentioned In Book

<ul>
    <li> "C-c C-." - "agda2-goal-and-context-and-inferred": Goal type, context and inferred type</li>
    <li> "M-." - "agda2-goto-definition-keyboard": Go to definition of identifier under point</li>
    <li> "C-x C-u =" - "describe-char": put your cursor on a symbol to get information about it</li>
</ul>

## Meetings

### 4/11/22
**Attendees:** Olek, Artem, John Li, Matt

**Summary:** We read through [Connectives](https://plfa.github.io/Connectives/) up before `disjunction is sum`. We noted just how fragile the constructor notation is here: spaces really matter! `⟨_,_⟩` is a function, `⟨ _ , _ ⟩` is a product, and `⟨_ ,_⟩` or any other variation is a syntax error. We also discussed how Agda seems to build in extra simplification for record types.

**Homework:** Do the exercise `⇔≃×`

### 4/04/22
**Attendees:** Olek, Artem, John Li, Andrew

**Summary:** We finished reading [Isomorphism](https://plfa.github.io/Isomorphism/), and the binary exercise (which was just copy and pasting from Induction and then constructing the record). Next time we will read [Connectives](https://plfa.github.io/Connectives/). We read just the few first sentences, and discussed how you can nest and partially apply the tuple constructor.

**Homework:** None for this week!

### 3/21/22
**Attendees:** Olek, Artem, John Li, Matt

**Summary:** We finished reading [Equality](https://plfa.github.io/Equality/), and started reading [Isomorphism](https://plfa.github.io/Isomorphism/) up through `Isomorphism`. Next time we will continue reading with `Isomorphism as an equivalence`.

**Homework:** None for this week!

### 3/14/22
**Attendees:** Olek, Artem, John Li, Matt

**Summary:** We continued reading [Equality](https://plfa.github.io/Equality/), and got hung up on `Rewriting Expanded`. We spent a while examining how the multi pattern match worked. We spent part of the time reading through the [McBride 2004 paper](http://strictlypositive.org/vfl.pdf) to see how with abstractions worked, and found the examples on page 20 somewhat informative. We also played around with some minimal examples, and found that the strategy for desugaring a with clause into a where defined helper function had some heuristics for argument ordering that weren't necessarily easy to follow. We failed to break these heuristics and convinced ourselves it would be hard to, assuming our understanding of how they work is correct!

**Homework:** None for this week!


### 2/28/22
**Attendees:** Olek, Artem, John Li, Matt

**Summary:** We started reading [Equality](https://plfa.github.io/Equality/), and got up to `Multiple Rewrites`. 

**Homework:** Do `<=-Reasoning` if you're feeling particularly motivated.

### 2/21/22
**Attendees:** Olek, Artem, John Li

**Summary:** We worked through the `trichotomy` and `o+o=e`, exercises. We notably spent some time thinking about how to search for definitions, and found C-c C-z to be helpful for that. Next time, we will start reading [Equality](https://plfa.github.io/Equality/)

**Homework:** Do the `o+o=e` and `Bin-predicates` exercises.

### 2/14/22
**Attendees:** Olek, Julia, Artem, John Li, Andrew

**Summary:** We worked through the `*-mono-<=`, `<-trans`, `<=-iff-<`, and `<-trans-revisited` exercises. Next time, we will go over the remaining homework and start reading [Equality](https://plfa.github.io/Equality/)

**Homework:** Do the `trichotomy` and `Bin-predicates` exercises.


### 2/7/22
**Attendees:** Olek, Artem, Julia, John Li

**Summary:** We continued reading [Relations](https://plfa.github.io/Relations/) up through the section **Monotonicity**.

**Homework:** Do the `*-mono-<=` exercise, and if you can, read through strict inequality and do the exercises there.

### 1/31/22
**Attendees:** Olek, Artem, Julia, John Li, Andrew

**Summary:** We read [Relations](https://plfa.github.io/Relations/) up through the section **Reflexivity**, and collaboratively did the `orderings` exercise. 

**Homework:** Review an exercise in [Induction](https://plfa.github.io/Induction/) to refamiliarize yourself with keybindings. [Naturals](plfa.github.io/Naturals/) has a short list of useful keybindings, and the [agda-mode doc](https://agda.readthedocs.io/en/latest/tools/emacs-mode.html) has a much more in depth list.
