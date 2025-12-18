


## Introduction - A Knowledge Based Agent

Imagine a dangerous world filled with lava, the only respite a far away oasis. We would like our agent to be able to safely navigate from its current position to the oasis. 

In reinforcement learning, we assume that the only guidance we can give is a reward function which will try to nudge the agent in the right direction, like a game of ’hot or cold’. As the agent explores and collects more observations about the world, it gradually learns to associate some actions with positive future reward and others with undesirable, scalding death. This way, it might learn to recognize certain cues from the world and act accordingly. For example, if it feels the air getting hot it should turn the other way. 

However, we might consider an alternative strategy. Instead let’s tell the agent some facts about the world and allow it to reason about what to do based on the information at hand. If we told the agent that air gets hot and hazy around pits of lava, or crisp and clean around bodies of water, then it could reasonably infer what areas of the landscape are dangerous or safe based on its readings of the atmosphere. This alternative type of agent is known as **a knowledge based agent.** Such an agent maintains a knowledge base, which is **a collection of logical sentences** that encodes what we have told the agent and what it has observed. The agent is also able to perform **logical inference** to draw new conclusions.

Like other languages, logic has multiple dialects. We will introduce two: **propositional logic** and **first order logic**.



## Propositional Logic
(只有命题和谓词，没有量词)


**Propositional logic** is written in sentences composed of **proposition symbols**, possibly joined by logical connectives. A proposition symbol is generally represented as a single uppercase letter. Each proposition symbol stands for an atomic proposition about the world. A **model** is an assignment of true or false to all the proposition symbols, which we might think of as a "possible world". For example, if we had the propositions A = "today it rained" and B = "I forgot my umbrella" then the possible models (or "worlds") are: 

1. {A=true, B=true} ("Today it rained and I forgot my umbrella.") 
2. {A=true, B=false} ("Today it rained and I didn’t forget my umbrella.") 
3. {A=false, B=true} ("Today it didn’t rain and I forgot my umbrella.") 
4. {A=false, B=false} ("Today it didn’t rain and I did not forget my umbrella.") 

In general, for N symbols, there are **2^N possible models**. We say a sentence is **valid** if it is true in all of these models (e.g. the sentence True), **satisfiable** if there is at least one model in which it is true, and **unsatisfiable** if it is not true in any models. For example, the sentence A∧B is satisfiable because it is true in model 1, but not valid since it is false in models 2, 3, 4. On the other hand ¬A∧A is unsatisfiable as no choice for A returns True.

![[Pasted image 20251125091831.png]]

**任何逻辑表达式都可以转化为CNF，因为合取，析取和-是完备的。**

One particularly useful syntax in propositional logic is the **conjunctive normal form or CNF** which is a conjunction of clauses, each of which a disjunction of literals. It has the general form (P1 ∨···∨Pi)∧···∧ (Pj ∨···∨Pn), i.e. it is an **‘AND’** of ‘**OR**’s.




### Propositional Logical Inference

We say that a sentence A **entails** another sentence B if in all models that A is true, B is as well, and we represent this relationship as A |= B. Note that if A |= B then the models of A are a subset of the models of B, (M(A) ⊆M(B)). The inference problem can be formulated as figuring out whether KB |= q, where KB is our knowledge base of logical sentences, and q is some query. For example, if Elicia has avowed to never set foot in Crossroads again, we could infer that we will not find her when looking for friends to sit with for dinner. 

We draw on two useful theorems to show entailment:

i.) (A |= B iff A ⇒B is valid). Proving entailment by showing that A ⇒ B is valid is known as **a direct proof**. 

ii.) (A |= B iff A∧¬B is unsatisfiable). Proving entailment by showing that A∧¬B is unsatisfiable is known as **a proof by contradiction.**

这个理论的最终目的是从**Knowledge Base**推出未知结论。接下来我们将介绍两个相关的算法。




## Model Checking

### DPLL algorithm


给定一个未知的结论，证明或证伪的方法之一是举出真值表，遍历所有情况。然而，简单的枚举的复杂度是O(2<sup>n</sup>).

更为高效的DPLL算法采取了三项优化措施。尽管极端情况下，DPLL会退化为暴力枚举，理论复杂度仍然是O(2<sup>n</sup>)，但是实践之中DPLL表现非常出色。优化过后的变体CPCL性能还要更优秀。

**优化措施如下：**
1.**Early Termination**: A clause is true if any of the symbols are true. Therefore the sentence could be known to be true even before all symbols are assigned. Also, a sentence is false if any single clause is false. Early checking of whether the whole sentence can be judged true or false before all variables are assigned can prevent unnecessary meandering down subtrees.
**（对于已经确定的子句提前终止计算）**

2.**Pure Symbol Heuristic:** A pure symbol is a symbol that only shows up in its positive form (or only in its negative form) throughout the entire sentence. Pure symbols can immediately be assigned true or false. For example, in the sentence (A∨B)∧(¬B∨C)∧(¬C∨A), we can identify A as the only pure symbol and can immediately A assign to true, reducing the satisfying problem to one of just finding a satisfying assignment of (¬B∨C). 
**（若一个命题仅仅以negative或nonnegative的形式出现，则直接赋值为True）**


3.**Unit Clause Heuristic**: A unit clause is a clause with just one literal or a disjunction with one literal and many falses. In a unit clause, we can immediately assign a value to the literal, since there is only one valid assignment. For example, B must be true for the unit clause (B∨ false∨···∨ false) to be true.
**（单个逻辑命题一定为True）**


伪代码如下：

![[Pasted image 20251125094203.png]]

**关注伪代码函数中的三个参数：**

- **_model_** is a list of the symbols we've assigned so far, and their values. For example, {A:T,B:F}{A:T,B:F} tells us the values of two symbols assigned so far.
    
- **_symbols_** is a list of unassigned symbols that still need assignments.
    
- **_clauses_** is a list of clauses (disjunctions) in CNF that still need to be considered on this call or future recursive calls to DPLL.


#### 3 DPLL: Example

Suppose we have the following sentence in conjunctive normal form (CNF):

(¬N∨¬S)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)∧(S)

We want to use the DPLL algorithm to determine whether it is satisfiable. Suppose we use a fixed variable ordering (alphabetical order) and a fixed value ordering (true before false).

On each recursive call to the DPLL function, we keep track of three things:

- **_model_** is a list of the symbols we've assigned so far, and their values. For example, {A:T,B:F}{A:T,B:F} tells us the values of two symbols assigned so far.
    
- **_symbols_** is a list of unassigned symbols that still need assignments.
    
- **_clauses_** is a list of clauses (disjunctions) in CNF that still need to be considered on this call or future recursive calls to DPLL.

In other words, each call to DPLL is solving a smaller satisfiability problem, usually with fewer clauses, fewer symbols, and a model with some symbols already assigned.

We start by calling DPLL with an empty _model_ (no symbols assigned yet), _symbols_ containing all the symbols in the original sentence, and _clauses_ containing all the clauses in the original sentence.

Our initial DPLL call looks like this:

- **_model_**: {}
    
- **_symbols_**: [L,M,N,P,Q,R,S][L,M,N,P,Q,R,S]
    
- **_clauses_**: (¬N∨¬S)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)∧(S)(¬N∨¬S)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)∧(S)
    

First, we apply early termination: we check if given the current model, every clause is true, or at least one clause is false. Since the model hasn't assigned any symbol yet, we don't know which clauses are true or false yet.

Next, we check for pure literals. There are no symbols that only appear in a non-negated form, or symbols that only appear in a negated form, so there are no pure literals that we can simplify. For example, NN is not a pure literal because the first clause uses the negated ¬N¬N, and the second clause uses the non-negated NN.

Next, we check for unit clauses (clauses with just one symbol). There's one unit clause SS. For this overall sentence to be true, we know that SS has to be true (there's no other way to satisfy that clause). Therefore, we can make another call to DPLL with SS assigned to true in our model, and SS removed from the list of symbols that still need assignments.

Our second DPLL call looks like this:

- **_model_**: {S:T}{S:T}
    
- **_symbols_**: [L,M,N,P,Q,R][L,M,N,P,Q,R]
    
- **_clauses_**: (¬N∨¬S)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)∧(S)(¬N∨¬S)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)∧(S)
    

First, we can simplify the clauses by substituting in the new assignment (SS is true, and ¬S¬S is false) from our model:

(¬N∨F)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)∧(T)
(¬N)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)

With our new simplified clauses, we can check for early termination. We still don't have enough information to conclude that all sentences are true, or at least one sentence is false.

Next, we check for pure literals. As before, there are no symbols that only appear in a non-negated form, or symbols that appear in a negated form.

Next, we check for unit clauses. There's one unit clause (¬N)(¬N). For this overall sentence to be true, (¬N)(¬N) must be true, so NN must be false.

Therefore, we can make another call to DPLL with NN assigned to false in our model, and NN removed from the list of symbols that still need assignments. We can also use the simplified clause that we computed from this call in DPLL (where we simplified SS out of the clauses).

Our third DPLL call looks like this:

- **_model_**: {S:T,N:F}{S:T,N:F}
    
- **_symbols_**: [L,M,P,Q,R][L,M,P,Q,R]
    
- **_clauses_**: (¬N)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)(¬N)∧(M∨Q∨N)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨N)∧(¬R∨¬L)
    

The first thing we do on this call is simplifying clauses by substituting in the new assignment (NN is false, and ¬N¬N is true) from our model:

(T)∧(M∨Q∨F)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P∨F)∧(¬R∨¬L)

(M∨Q)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

With our new simplified clause, we check for early termination, and then we check for pure literals. As before, we don't find either one.

Next, we check for unit clauses. We don't find any clauses with just one symbol left.

At this point, we need to try to assign a value to a variable. From our fixed variable ordering, we'll assign MM first, and from our fixed value ordering, we'll try making MM true first. If assigning MM true leads to an unsatisfiable sentence, then we need to backtrack and try again with MM assigned to false. If assigning MM false also leads to an unsatisfiable sentence, then we'll know that the entire sentence is unsatisfiable. In other words, we'll now make two recursive calls to DPLL, one with MM true and one with MM false, and check if either one produces a satisfiable assignment.

On the first DPLL call on the branch with MM true, we'll add MM true to our model, and use the simplified clause from the previous call:

- **_model_**: {S:T,N:F,M:T}{S:T,N:F,M:T}
    
- **_symbols_**: [L,P,Q,R][L,P,Q,R]
    
- **_clauses_**: (M∨Q)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

First, we simplify clauses by substituting in the new assignment (MM true) from our model:

(T∨Q)∧(L∨F)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)
(L)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

With our new simplified clause, we check for early termination; as before, we don't find it. However, we do find a pure literal, ¬Q¬Q (recall that since there are no instances of QQ and only instances of ¬Q¬Q, this counts as a pure literal). We set QQ to be false so that ¬Q¬Q can be true and proceed.

On our second DPLL call on the branch with MM true:

- **_model_**: {S:T,N:F,M:T,Q:F}{S:T,N:F,M:T,Q:F}
    
- **_symbols_**: [L,P,R][L,P,R]
    
- **_clauses_**: (L)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)
    

We simplify our clauses accordingly:

(L)∧(L∨T)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)
(L)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

Checking for early termination and pure literals, we find neither. We do find the unit clause (L)(L) which we can then set to true.

On the next call in this same branch with MM being true, we now have:

- **_model_**: {S:T,N:F,M:T,Q:F,L:T}{S:T,N:F,M:T,Q:F,L:T}
    
- **_symbols_**: [P,R][P,R]
    
- **_clauses_**: (L)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)
- (L)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)
    

Let's simplify our clauses:

(T)∧(F∨¬P)∧(R∨P)∧(¬R∨F)(T)∧(F∨¬P)∧(R∨P)∧(¬R∨F)
(¬P)∧(R∨P)∧(¬R)(¬P)∧(R∨P)∧(¬R)

Checking for early termination and pure literals, we find nothing. When checking for unit clauses, we find (¬P)(¬P). Let's set that entire expression to true, i.e. setting PP to false, for the next DPLL call.

Our next call proceeds as follows:

- **_model_**: {S:T,N:F,M:T,Q:F,L:T,P:F}{S:T,N:F,M:T,Q:F,L:T,P:F}
    
- **_symbols_**: [R][R]
    
- **_clauses_**: (¬P)∧(R∨P)∧(¬R)
- (¬P)∧(R∨P)∧(¬R)

We simplify with PP being set to false and get the clauses:

(T)∧(R∨F)∧(¬R)(T)∧(R∨F)∧(¬R)
(R)∧(¬R)(R)∧(¬R)

We check for early termination. We note that this sentence has both RR and ¬R¬R, which cannot both be satisfied at the same time. At this point, we can say that this sentence is unsatisfiable.

Because the MM true branch has ended in an unsatisfiable sentence, we backtrack to the point before assigning MM true, and we make a DPLL call with MM false instead. Our first DPLL call on the branch with MM false:

- **_model_**: {S:T,N:F,M:F}{S:T,N:F,M:F}
    
- **_symbols_**: [L,P,Q,R][L,P,Q,R]
    
- **_clauses_**: (M∨Q)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L
- (M∨Q)∧(L∨¬M)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

We simplify clauses by substituting in the new assignment (MM false) from our model:

(F∨Q)∧(L∨T)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)
(Q)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

We aren't able to terminate early, and we don't find any pure literals. We find a unit clause QQ, so we make another call to DPLL with QQ true (and removed from our symbols list).

Our second DPLL call on the branch with MM false:

- **_model_**: {S:T,N:F,M:F,Q:T}{S:T,N:F,M:F,Q:T}
    
- **_symbols_**: [L,P,R][L,P,R]
    
- **_clauses_**: (Q)∧(L∨¬Q)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

Substituting the new assignment (QQ true) into our clauses:

(T)∧(L∨F)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)
(L)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

We aren't able to terminate early, and we don't find any pure literals. We find a unit clause LL, so we make another DPLL call with LL true (and removed from our symbols list).

Our third DPLL call on the branch with MM false:

- **_model_**: {S:T,N:F,M:F,Q:T,L:T}{S:T,N:F,M:F,Q:T,L:T}
    
- **_symbols_**: [P,R][P,R]
    
- **_clauses_**: (L)∧(¬L∨¬P)∧(R∨P)∧(¬R∨¬L)

Substituting the new assignment (LL true) into our clauses:

(T)∧(F∨¬P)∧(R∨P)∧(¬R∨F)
(¬P)∧(R∨P)∧(¬R)

We aren't able to terminate early, and we don't find any pure literals. We find two unit clauses (¬P)(¬P) and (¬R)(¬R). By our variable ordering, we choose PP first, and so we make another DPLL call with PP false (and removed from our symbols list).

Our third DPLL call on the branch with MM false:

- **_model_**: {S:T,N:F,M:F,Q:T,L:T,P:F}{S:T,N:F,M:F,Q:T,L:T,P:F}
    
- **_symbols_**: [R][R]
    
- **_clauses_**: (¬P)∧(R∨P)∧(¬R)(¬P)∧(R∨P)∧(¬R)
    

Substituting the new assignment (PP false) into our clauses:

(T)∧(R∨F)∧(¬R)
(R)∧(¬R)

We check for early termination. We note that this sentence has both RR and ¬R¬R, which cannot both be satisfied at the same time. At this point, we can say that this sentence is unsatisfiable.

Because the MM true assignment resulted in an unsatisfiable sentence, and the MM false assignment resulted in an unsatisfiable sentence, we can conclude that this entire sentence is unsatisfiable, and we're done.









### Theorem Proving - Forward Chaining Algorithm

**另一种推理方法是正向推理。例如，如果我们已知 A推出B， A为T， 则B为T**



Wecould also prove entailment using three rules of inference: 
1. If our knowledge base contains A and A ⇒ B we can infer B (Modus Ponens). 
2. If our knowledge base contains A∧B we can infer A. We can also infer B. (And-Elimination). 
3. If our knowledge base contains A and B we can infer A∧B (Resolution). 

The last rule forms the basis of the resolution algorithm which iteratively applies it to the knowledge base and to the newly inferred sentences until either q is inferred, in which case we have shown that KB |= q, or there is nothing left to infer, in which case KB ̸|= q. Although this algorithm is both **sound** (the answer will be correct) and **complete** (the answer will be found) it runs in worst case time that is **exponential in the size of the knowledge base**. 

However, in the special case that our knowledge base only has literals (symbols by themselves) and impli cations: (P1∧···∧Pn ⇒Q)≡(¬P1∨···∨¬P2∨Q), we can prove entailment in time linear to the size of the knowledge base. One algorithm, **forward chaining** iterates through every implication statement in which the **premise** (left hand side) is known to be true, adding the **conclusion** (right hand side) to the list of known facts. This is repeated until q is added to the list of known facts, or nothing more can be inferred.

在KB全部由推出式子组成的前提下，可以用 forward Chaining 算法快速解决问题。

**伪代码如下：**
![[Pasted image 20251125164030.png]]

**注意理解伪代码之中的3个参数：**

Suppose we had the following knowledge base: 
1.A→B 
2.A→C 
3.B∧C→D 
4.D∧E →Q 
5.A∧D→Q 
6.A (equivalent to True → A)

Our starting state looks like this: 
• count: \[1,1,2,2,2,0] 
• inferred: {A : F,B : F,C : F,D : F,E : F,Q : F} 
• agenda: \[A]



#### Forward Chaining: Example

Suppose we had the following knowledge base:

1. A→B
2. A→C
3. B∧C→D
4. D∧E→Q
5. A∧D→Q
6. A


We'd like to use forward chaining to determine if QQ is true or false.

To initialize the algorithm, we'll initialize a list of numbers countcount. The iith number in the list tells us how many symbols are in the premise of the iith clause. For example, the third clause B∧C→D has 2 symbols (BB and CC) in its premise, so the third number in our list should be 2. Note that the sixth clause A has 0 symbols in its premise, because it is equivalent to True →A.

Then, we'll initialize inferredinferred, a mapping of each symbol to true/false. This tells us which symbols we've found to be true. Initially, all symbols will be false, because we haven't proven any symbols to be true yet.

Finally, we'll initialize a list of symbols agenda, which is a list of symbols that we can prove to be true, but have not propagated the effects of yet. For example, if D were in the agenda, this would indicate that we're ready to prove that D is true, but we still need to check how that affects any of the other clauses. Initially, _agenda_ will only contain the symbols we directly know to be true, which is just AA here. (In other words, _agenda_ starts with any clauses with 0 symbols in its premise.)

Our starting state looks like this:

- **_count_**: \[1,1,2,2,2,0]
- **_inferred_**: {A:F,B:F,C:F,D:F,E:F,Q:F}
- **_agenda_**: \[A]


On each iteration, we'll pop an element off _agenda_. Here, there's only one element that we can pop off: A. The symbol we popped off is not the symbol we want to analyze (Q), so we're not done with the algorithm yet.

According to the _inferred_ table, A is false. However, since we've just popped AA off the agenda, we're able to set it to true.

Next, we need to propagate the consequences of A being true. For each clause where A is in the premise, we'll decrement its corresponding count to indicate that there is one fewer symbol in the premise that needs to be checked. In this example, clauses 1, 2, and 5 contain A in the premise, so we'll decrement elements 1, 2, and 5 in _count_.

Finally, we check if any clauses have reached a count of 0. We note that this happened on clauses 1 and 2. This indicates that every premise in clauses 1 and 2 have been satisfied, so the conclusions in clauses 1 and 2 are ready to be inferred. For example, in clause 1, all premises (just A here) have been satisfied, so the conclusion BB is ready to be inferred. We'll add the conclusions in clauses 1 and 2 to the agenda.

After iteration 0, our algorithm look like this:

- **_count_**: \[0,0,2,2,1,0]
- **_inferred_**: {A:T,B:F,C:F,D:F,E:F,Q:F}
- **_agenda_**: \[B,C]

On the next iteration, we'll pop an element off _agenda_. Here we've chosen to pop off BB. The symbol we popped off is not the symbol we want to analyze (Q), so we're not done with the algorithm yet.

According to the _inferred_ table, B is false. However, since we've just popped B off the agenda, we're able to set it to true.

Next, we need to propagate the consequences of BB being true. The only clause whereBB is in the premise is clause 3. We have to decrement its corresponding count.

Finally, we check if any clauses have reached a count of 0. None of the clauses have newly reached a count of 0, so we can't draw any new conclusions, and we can't add anything new to the agenda.

After iteration 1, our algorithm look like this:

- **_count_**: \[0,0,1,2,1,0]
- **_inferred_**: {A:T,B:T,C:F,D:F,E:F,Q:F}
- **_agenda_**: \[C]

Next, we’ll pop off C from the agenda (which is not Q so the algorithm isn’t done yet). We can set C to true on the inferred list.

To propagate the consequences of C being true, we decrement the count for clause 3 (the only clause with C in the premise).

Clause 3 has newly reached a count of 0, so we can add its conclusion, D, to the agenda.

After iteration 2, our algorithm look like this:

- **_count_**: \[0,0,0,2,1,0]
- **_inferred_**: {A:T,B:T,C:T,D:F,E:F,Q:F}
- **_agenda_**: \[D]

Next, we’ll pop off D from the agenda (not Q, so algorithm isn’t done). We can set D to true on the inferred list.

To propagate the consequences of D being true, we decrement the counts for clauses 4 and 5 (which contain D in the premise).

Clause 5 has newly reached a count of 0, so we add its conclusion, Q, to the agenda.

After iteration 3, our algorithm look like this:

- **_count_**: \[0,0,0,1,0,0]
- **_inferred_**: {A:T,B:T,C:T,D:T,E:F,Q:F}
- **_agenda_**: \[Q]

Next, we’ll pop off Q from the agenda. This is the symbol we wanted to evaluate, and popping it off the agenda indicates that it has been proven to be true. We conclude that Q is true and finish the algorithm.



## First-Order Logic

The second dialect of logic, **first-order logic (FOL)**, is more expressive than propositional logic and uses objects as its basic components. With first-order logic we can describe relationships between objects and apply functions to them. Each object is represented by **a constant symbol**, each relationship by a **predicate symbol**, and each function by a **function symbol**. 

The following table summarizes the first order logic syntax.

![[Pasted image 20251125201445.png]]

**Tips: 表示条推出结论用 => 而不是 ^**


**Terms** in first-order logic are logical expressions that refer to an object. The simplest form of terms are constant symbols. However we don’t want to define distinct constant symbols for every possible object. For example, if we want to refer to John’s left leg and Richard’s left leg, we can do so by using **function symbols** like Leftleg(John) and Leftleg(Richard). **Function symbols are just another way to name objects and are not actual functions.**

**Atomic sentences** in first-order logic are descriptions of relationships between objects, and are true if the relationship holds. An example of an atomic sentence is Brother(John,Richard) which is formed by a predicate symbol followed by a list of terms inside the parentheses. **Complex sentences** of first order logic are analogous to those in propositional logic and are atomic sentences connected by logical connectives.

Naturally we would like ways to describe entire collections of objects. For this we use quantifiers. The **universal quantifier ∀**, has the meaning “for all,” and the **existential quantifier ∃**, has the meaning “there exists.”

For example, if the set of objects in our world is the set of all debates, the sentence ∀a, TwoSides(a) could be translated as “there are two sides to every debate”. If the set of objects in our world is people, the sentence ∀x,∃y, SoulMate(x,y) would mean “for all people, there is someone out there who is their soulmate. The **anonymous variables** a,x,y are stand-ins for objects, and can **be substituted for actual objects**, for example, substituting Laura for x into our second example would result in a statement that “there is someone out there for Laura.”

Finally, we use **the equality symbol** to signify that two symbols refer to the same object. For example, the in credible sentence (Wife(Einstein) = FirstCousin(Einstein)∧Wife(Einstein) = SecondCousin(Einstein)) is true!



### First Order Logical Inference

**propositionalization ： translating the problem into propositional logic**
**Generalized Modus Ponens ：directly do inference with first-order logic**
**同样地，类似上文，两种解决方法。**
**列举真值表，暴力枚举，或者推理证实/证伪结论。**


### Logical Agents

![[Pasted image 20251125202639.png]]

**引入时间的概念，并建立时间的函数**
**状态发生改变 等价于 行为使其改变 并 (之前的状态 且 没有发生使其改变的行为)**

**successor-state axiom:**
![[Pasted image 20251125202815.png]]


## **来自project当中的经验**

### 检查路径是否可满足


**我们从t到t+1步构建KB的时候，包含3部分：**
**1、t时间的所有状态公理和t+1时间的所有状态公理。(例：吃豆人只能在t时刻出现在某一块区域内)**
**2、t时刻到t+1时刻的转移状态公理。该公理表现形式为一个”当且仅当“表达式。(如上图所示。)在吃豆人的语境中，这意味着添加每一个可能走的位置的转移公理的!!合取!!，因为真对应真，假对应假。**
**3、已知的条件。比如吃豆人在某一时刻在某一确定的位置。**

**注意：从KB推出未知结论的过程需要用合取而不是推出，因为KB需要始终保证是正确的。以及，在状态为0的时候，不需要增加状态转移公理。**

**为了避免0状态不加公理的情况，通常选择t时间增加t+1时间的公理。**

部分project代码如下：
Pacphysics Axiom 是状态公理
successorAxiom 是状态转移公理

```python
def allLegalSuccessorAxioms(
    t: int, walls_grid: List[List], non_outer_wall_coords: List[Tuple[int, int]]
) -> Expr:
    """walls_grid can be a 2D array of ints or bools."""
    all_xy_succ_axioms = []
    for x, y in non_outer_wall_coords:
        xy_succ_axiom = pacmanSuccessorAxiomSingle(x, y, t, walls_grid)
        if xy_succ_axiom:
            all_xy_succ_axioms.append(xy_succ_axiom)
    return conjoin(all_xy_succ_axioms)
    
    
    def pacmanSuccessorAxiomSingle(
    x: int, y: int, time: int, walls_grid: List[List[bool]] = None
) -> Expr:
    """
    Successor state axiom for state (x,y,t) (from t-1), given the board (as a grid representing the wall locations).
    Current <==> (previous position at time t-1) & (took action to move to x, y)
    Available actions are ['North', 'East', 'South', 'West']
    Note that STOP is not an available action.
    """
    now, last = time, time - 1
    possible_causes: List[Expr] = []  # enumerate all possible causes for P[x,y]_t
    # the if statements give a small performance boost and are required for q4 and q5 correctness
    if walls_grid[x][y + 1] != 1:
        possible_causes.append(
            PropSymbolExpr(pacman_str, x, y + 1, time=last)
            & PropSymbolExpr("South", time=last)
        )
    if walls_grid[x][y - 1] != 1:
        possible_causes.append(
            PropSymbolExpr(pacman_str, x, y - 1, time=last)
            & PropSymbolExpr("North", time=last)
        )
    if walls_grid[x + 1][y] != 1:
        possible_causes.append(
            PropSymbolExpr(pacman_str, x + 1, y, time=last)
            & PropSymbolExpr("West", time=last)
        )
    if walls_grid[x - 1][y] != 1:
        possible_causes.append(
            PropSymbolExpr(pacman_str, x - 1, y, time=last)
            & PropSymbolExpr("East", time=last)
        )
    if not possible_causes:
        return None
    "*** BEGIN YOUR CODE HERE ***"
    return PropSymbolExpr(pacman_str, x, y, time =now) % disjoin(possible_causes)
    "*** END YOUR CODE HERE ***"
    
    
def pacphysicsAxioms(
    t: int,
    all_coords: List[Tuple],
    non_outer_wall_coords: List[Tuple],
    walls_grid: List[List] = None,
    sensorModel: Callable = None,
    successorAxioms: Callable = None,
) -> Expr:
    """
    Given:
        t: timestep
        all_coords: list of (x, y) coordinates of the entire problem
        non_outer_wall_coords: list of (x, y) coordinates of the entire problem, excluding the outer border (these are the actual squares pacman can possibly be in)
        walls_grid: 2D array of either -1/0/1 or T/F. Used only for successorAxioms.
        Do NOT use this when making possible locations for pacman to be in.
        sensorModel(t, non_outer_wall_coords) -> Expr: function that generates
        the sensor model axioms. If None, it's not provided, so shouldn't be run.
        successorAxioms(t, walls_grid, non_outer_wall_coords) -> Expr: function that generates the sensor model axioms. If None, it's not provided, so shouldn't be run.
    Return a logic sentence containing all of the following:
        - for all (x, y) in all_coords:
            If a wall is at (x, y) --> Pacman is not at (x, y)
        - Pacman is at exactly one of the squares at timestep t.
        - Pacman takes exactly one action at timestep t.
        - Results of calling sensorModel(...), unless None.
        - Results of calling successorAxioms(...), describing how Pacman can end in various locations on this time step. Consider edge cases. Don't call if None.
    """
    pacphysics_sentences = []
  
    "*** BEGIN YOUR CODE HERE ***"
    wallLogics = []
    for pair in all_coords:
        wallLogics.append(
            PropSymbolExpr(wall_str, pair[0], pair[1])
            >> ~PropSymbolExpr(pacman_str, pair[0], pair[1], time=t)
        )
    pacphysics_sentences.append(conjoin(wallLogics))

    pacmanPositionLogic = []

    for pair in non_outer_wall_coords:
        pacmanPositionLogic.append(PropSymbolExpr(pacman_str, pair[0], pair[1], time=t))
    pacphysics_sentences.append(exactlyOne(pacmanPositionLogic))
  

    pacmanActionLogic = []
    for direction in DIRECTIONS:
        pacmanActionLogic.append(PropSymbolExpr(direction, time=t)
    pacphysics_sentences.append(exactlyOne(pacmanActionLogic))
  

    if sensorModel != None:
        result = sensorModel(t, non_outer_wall_coords)
        if result != None:
            pacphysics_sentences.append(result)
  
    if successorAxioms != None and t > 0:
        successorResult = successorAxioms(t, walls_grid, non_outer_wall_coords)
        if successorResult != None:
            pacphysics_sentences.append(successorResult)
    "*** END YOUR CODE HERE ***"

    return conjoin(pacphysics_sentences)
    


def checkLocationSatisfiability(x1_y1: Tuple[int, int], x0_y0: Tuple[int, int], action0, action1, problem):

    """
    Given:
        - x1_y1 = (x1, y1), a potential location at time t = 1
        - x0_y0 = (x0, y0), Pacman's location at time t = 0
        - action0 = one of the four items in DIRECTIONS, Pacman's action at time t = 0
        - action1 = to ensure match with autograder solution
        - problem = an instance of logicAgents.LocMapProblem
    Note:
        - there's no sensorModel because we know everything about the world
        - the successorAxioms should be allLegalSuccessorAxioms where needed
    Return:
        - a model where Pacman is at (x1, y1) at time t = 1
        - a model where Pacman is not at (x1, y1) at time t = 1
    """
    walls_grid = problem.walls
    walls_list = walls_grid.asList()
    all_coords = list(
        itertools.product(range(problem.getWidth() + 2), range(problem.getHeight() + 2)))
    non_outer_wall_coords = list(
        itertools.product(range(1, problem.getWidth() + 1), range(1, problem.getHeight() + 1))
    )
    KB = []
    x0, y0 = x0_y0
    x1, y1 = x1_y1
  
    # We know which coords are walls:
    map_sent = [PropSymbolExpr(wall_str, x, y) for x, y in walls_list]
    KB.append(conjoin(map_sent))


    "*** BEGIN YOUR CODE HERE ***"
    # Add pacphysics axioms
    KB.append(
        pacphysicsAxioms(
            0,
            all_coords,
            non_outer_wall_coords,
            walls_grid,
            None,
            allLegalSuccessorAxioms,
        )
    )
    KB.append(
        pacphysicsAxioms(
            1,
            all_coords,
            non_outer_wall_coords,
            walls_grid,
            None,
            allLegalSuccessorAxioms,
        )
    )
    KB.append(PropSymbolExpr(pacman_str, x0, y0, time=0))
    KB.append(PropSymbolExpr(action0, time=0))
    KB.append(PropSymbolExpr(action1, time=1))
    model1 = findModel(conjoin(KB + [PropSymbolExpr(pacman_str, x1, y1, time=1)]))
    model2 = findModel(conjoin(KB + [~PropSymbolExpr(pacman_str, x1, y1, time=1)]))

  

    return (model1, model2)

    "*** END YOUR CODE HERE ***"
```



**以上这段代码的最终目的是检测一个location是否可抵达。故需要构建一个KB来解决可判定性问题。**



### 寻路


**寻路是Logical Planning的一种。有关Logical Planning的一些概念如下：**

![[Pasted image 20251130210230.png]]


**基本思路是，不断的往KB中添加公理，每次循环检查目标是否可满足。如果可满足，从解中提取出目标路径。（只是最为应用展示，因为这种寻路速度非常慢。）**


```python
def positionLogicPlan(problem) -> List:

    """

    Given an instance of a PositionPlanningProblem, return a list of actions that lead to the goal.
    Available actions are ['North', 'East', 'South', 'West']
    Note that STOP is not an available action.
    Overview: add knowledge incrementally, and query for a model each timestep. Do NOT use pacphysicsAxioms.
    """
    walls_grid = problem.walls
    width, height = problem.getWidth(), problem.getHeight()
    walls_list = walls_grid.asList()
    x0, y0 = problem.startState
    xg, yg = problem.goal


    # Get lists of possible locations (i.e. without walls) and possible actions

    all_coords = list(itertools.product(range(width + 2), range(height + 2)))
    non_wall_coords = [loc for loc in all_coords if loc not in walls_list]
    actions = ["North", "South", "East", "West"]
    KB = []
  

    "*** BEGIN YOUR CODE HERE ***"

    KB.append(PropSymbolExpr(pacman_str, x0, y0, time=0))
    for t in range(50):
        print(t)
        KB.append(
            exactlyOne(
                [PropSymbolExpr(pacman_str, x, y, time=t) for (x, y) in non_wall_coords]
            )
        )
        model = findModel(conjoin(KB + [PropSymbolExpr(pacman_str, xg, yg, time=t)]))
        
        if model:
            return extractActionSequence(model, actions)
        KB.append(exactlyOne([PropSymbolExpr(action, time=t) for action in actions]))
        KB.append(
            conjoin(
                [
                    pacmanSuccessorAxiomSingle(x, y, t + 1, walls_grid)
                    for (x, y) in non_wall_coords
                ]
            )
        )

    "*** END YOUR CODE HERE ***"
```


You will need to code up the following sentences for your knowledge base, in the following pseudocode form:

- Add to KB: Initial knowledge: Pacman’s initial location at timestep 0
- for t in range(50) (because Autograder will not test on layouts requiring ≥50 timesteps)
    1. Print time step; this is to see that the code is running and how far it is.
    2. Add to KB: Initial knowledge: Pacman can only be at `exactlyOne` of the locations in `non_wall_coords` at timestep tt. This is similar to `pacphysicsAxioms`, but don’t use that method since we are using `non_wall_coors` when generating the list of possible locations in the first place (and `walls_grid` later).
    3. Is there a satisfying assignment for the variables given the knowledge base so far? Use `findModel` and pass in the Goal Assertion and KB.
        - If there is, return a sequence of actions from start to goal using `extractActionSequence`.
        - Here, Goal Assertion is the expression asserting that Pacman is at the goal at timestep tt.
    4. Add to KB: Pacman takes exactly one action per timestep.
    5. Add to KB: Transition Model sentences: call `pacmanSuccessorAxiomSingle(...)` for all possible pacman positions in `non_wall_coords`.


### 吃豆寻路

**原理是一样的，但是把每次KB终止的情况改为所有豆子都为false，每次迭代为每个豆子增加状态转移公理。**

```python
def foodLogicPlan(problem) -> List:

    """
    Given an instance of a FoodPlanningProblem, return a list of actions that help Pacman eat all of the food.
    Available actions are ['North', 'East', 'South', 'West']
    Note that STOP is not an available action.
    Overview: add knowledge incrementally, and query for a model each timestep. Do NOT use pacphysicsAxioms.
    """
    walls = problem.walls
    width, height = problem.getWidth(), problem.getHeight()
    walls_list = walls.asList()
    (x0, y0), food = problem.start
    food = food.asList()
  

    # Get lists of possible locations (i.e. without walls) and possible actions
    all_coords = list(itertools.product(range(width + 2), range(height + 2)))
    non_wall_coords = [loc for loc in all_coords if loc not in walls_list]
    actions = ["North", "South", "East", "West"]
  
    KB = []
  
    "*** BEGIN YOUR CODE HERE ***"
    def get_food_successor_axiom(food: List, time: int) -> Expr:
        food_list = []
        for x, y in food:
            expression = conjoin(
                [
                    PropSymbolExpr(food_str, x, y, time=time),
                    ~PropSymbolExpr(pacman_str, x, y, time=time),
                ]
            )
            food_list.append(PropSymbolExpr(food_str, x, y, time=time + 1) % expression)
        return conjoin(food_list)

    KB.append(PropSymbolExpr(pacman_str, x0, y0, time=0))
    KB += [PropSymbolExpr(food_str, x, y, time=0) for (x, y) in food]
    for t in range(50):
        print(t)
        KB.append(
            exactlyOne([PropSymbolExpr(pacman_str, x, y, time=t) for (x, y) in non_wall_coords])
        )
        model = findModel(conjoin(KB + [~PropSymbolExpr(food_str, x, y, time=t) for (x, y) in food]))
        if model:
            return extractActionSequence(model, actions)
        KB.append(exactlyOne([PropSymbolExpr(action, time=t) for action in actions]))
        KB.append(
            conjoin(
                [
                    pacmanSuccessorAxiomSingle(x, y, t + 1, walls)
                    for (x, y) in non_wall_coords
                ]
            )
        )
        KB.append(get_food_successor_axiom(food, t))
  
    "*** END YOUR CODE HERE ***"
```



### 循环找图寻路(Simultaneous Localization and Mapping)


```python
def slam(problem, agent) -> Generator:

    """
    problem: a SLAMProblem instance
    agent: a SLAMLogicAgent instance
    """
    pac_x_0, pac_y_0 = problem.startState
    KB = []
    all_coords = list(
        itertools.product(range(problem.getWidth() + 2), range(problem.getHeight() + 2))
    )
    non_outer_wall_coords = list(
        itertools.product(
            range(1, problem.getWidth() + 1), range(1, problem.getHeight() + 1)
        )
    )

    # map describes what we know, for GUI rendering purposes. -1 is unknown, 0 is open, 1 is wall
    known_map = [
        [-1 for y in range(problem.getHeight() + 2)]
        for x in range(problem.getWidth() + 2)
    ]
  
    # We know that the outer_coords are all walls.
    outer_wall_sent = []
    for x, y in all_coords:
        if (x == 0 or x == problem.getWidth() + 1) or (
            y == 0 or y == problem.getHeight() + 1
        ):
            known_map[x][y] = 1
            outer_wall_sent.append(PropSymbolExpr(wall_str, x, y))
    KB.append(conjoin(outer_wall_sent))

    "*** BEGIN YOUR CODE HERE ***"
    KB.append(PropSymbolExpr(pacman_str, pac_x_0, pac_y_0, time=0))
    KB.append(PropSymbolExpr(wall_str, x, y))
    known_map[pac_x_0][pac_y_0] = 0

    for t in range(agent.num_timesteps):
        # Add pacphysics, action, and percept information to KB
        KB.append(
            pacphysicsAxioms(
                t,
                all_coords,
                non_outer_wall_coords,
                known_map,
                SLAMSensorAxioms,
                SLAMSuccessorAxioms,
            )
        )
        KB.append(PropSymbolExpr(agent.actions[t], time=t))
        KB.append(numAdjWallsPerceptRules(t, agent.getPercepts()))

        # add known walls
        for x, y in non_outer_wall_coords:
            model = entails(conjoin(KB), PropSymbolExpr(wall_str, x, y))
            if model:
                KB.append(PropSymbolExpr(wall_str, x, y))
                known_map[x][y] = 1
                continue
            model = entails(conjoin(KB), ~PropSymbolExpr(wall_str, x, y))
            if model:
                KB.append(~PropSymbolExpr(wall_str, x, y))
                known_map[x][y] = 0
                continue
  
        # Find possible pacman locations with updated KB
        possible_locations = []
        for x, y in non_outer_wall_coords
            model = entails(conjoin(KB), PropSymbolExpr(pacman_str, x, y, time=t))
            if model:
                KB.append(PropSymbolExpr(pacman_str, x, y, time=t))
                possible_locations.append((x, y))
                continue
            model = entails(conjoin(KB), ~PropSymbolExpr(pacman_str, x, y, time=t))
            if model:
                KB.append(~PropSymbolExpr(pacman_str, x, y, time=t))
                continue
            model = findModel(conjoin(KB + [PropSymbolExpr(pacman_str, x, y, time=t)]))
            if model:
                possible_locations.append((x, y))
        agent.moveToNextState(agent.actions[t])
  
        "*** END YOUR CODE HERE ***"
        yield (known_map, possible_locations)
```







## Summary

Summary In this note, we introduced the concept of logic which knowledge-based agents can use to reason about the world and make decisions. We introduced the language of logic, its syntax and the standard logical equivalences. Propositional logic is a simple language that is based on proposition symbols and logical connectives. First-order logic is a representation language more powerful than propositional logic. The syntax of first-order logic builds on that of propositional logic, using terms to represent objects and universal and existential quantifiers to make assertions. 

We further described the DPLL algorithm used to check satisfiability (SAT problem) in propositional logic. It is a depth-first enumeration of possible models, using early termination, pure symbol heuristic and unit clause heuristic to improve performance. The forward chaining algorithm can be used for reasoning when our knowledge base consists solely of literals and implications in propositional logic. 

Inference in first-order logic can be done directly by using rules like Generalized Modus Ponens or by propositionalization, which translates the problem into propositional logic and uses a SAT solver to draw conclusions.






