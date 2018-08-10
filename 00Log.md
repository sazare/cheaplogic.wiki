#### 20180811(JST)(Sat)
1. now run on Julia1.0

#### 20180617(Sun)
1. (Hypothesis)
   - Logic is an important aspect of our thought, and AI.
   - ML can create/simulate a Logic.
   - But, it takes costs.
   - So, Logic is a special meaning.

#### 20180616(Sat)
- In Machine learning especially image learning, what is recognized?
  - What ML learned if it learned pictures of cats, moreover, the ML may distinguish a cat from others.
  - ML just recognizes a picture as NxM pixcels. it should not recognize the cat itself in the picture.
  - After training, ML says the picture is a cat, but it seems an illusion of human.
- ML recognizes two picture's cats are same too. But it means the pictures are something same, not a same cat.
  - For identified the cat, many information needed. If the picture is took same place and same time, the cat in the picture may be same. But it should not be enough. 
    - ident001.cnf is a sample code for this situation.
  - What is the definition of identical one. Especially for ML. (question)
  - In a picture of a cat, for ML the cat image is not special. 
  - What is 'identical' for ML? 
    - If the camera is placed at a fixed position, the pictures of the camera perhaps have identical property.
      - It may mean the same view from a same point.
- ident002.cnf, consider 'identical' with same place, near time, and high probability.
  -- seems almost work.


#### 20180615(Fri)
- These days, I think about axioms be able to dynamically change.
  - Given A_1, A_2, two sets of axiom, what is the relation of Th(A_1) and Th(A_2)? Where Th(A) is the set of all theorems of A.
  - A_2 = A_1 - a_1 or = A_1 + a_1 and so on.
  - Small number of axioms changes may be assumed.

#### 20180610(Sun)
- In his001.cnf, the #3 below makes a proof make Y b.
  Obviously, because U can't be renamed.
```
[Y].[-A(c,Y)] #?? d,e
[x,U,z].[-A(x,U),-P(U,z),+A(x,z)] #3 -- no []
[].[+P(a,b)]
[].[+P(b,c)]
[].[+P(c,d)]
[].[+P(d,e)]
[].[+P(e,f)]
```
If U was y, it can't be happened.

* this is just memo. 
On the other hand, in his002.cnf, without U, the same things happened.
```
[Y].[-A(c,Y)]
[x,y,z].[-A(x,y),-P(y,z),+A(x,z)]
[].[+P(a,b)]
[].[+P(b,c)]
[].[+P(c,d)]
[].[+P(b,e)]
[].[+P(b,f)]

#additional nodes
[].[+P(c,f)]
[].[+P(k,c)]
```
Uuum. Now it is not happened. 



#### 20180609(Sat)
- I added a note to show how analyze the proofs. It is in progress, but I may forget it.
- The last week, I thought...
  1. A proving system over axioms dynamically can change.
  2. If a relation p(x,y) and Rel(p,x,y) interchangeable, 'Logic' can have something special rather than 'computation', where Rel is a predicate for Relation. Is it true?

#### 20180603(Sun)
- Struggle the gap of between mgus and renames...
  - change printatrace1() for investigating more detail.
  - a problem: when [v1]R1, [v2]R2 -> [v3]R3, how the [v]'s are manipulated.
    - now, [v1],[v2] are sequentially applied and added it to R3
      - Obviously, it should be nonsense. 

#### 20180602(Sat)
- in implementing information of proof.
 - almost done. dop001.cnf seems good. 
 - in his001.cnf, 
   - as A(a,f) has no info. because it just refutable or no is the info.
   - as A(f, Y) has info as Y is a follower. But some not conj doesn't make correct answer.
   - and some answer is just variable. I will continue to investigate it.
- In C x C -> R (a resolution with same clause with different literals), an rename should happen.
  It is true in pairing context. But, in a proof start with not conj(unit), and linear resolution, it couldn't happen. Is it correct? In his001.cnf's some not conjs, some answers I expect didn't happen. It may be concerned...

- in last week, I consider the possibility of the quantified vars as box.
  - not finished.

#### 20180525(Sun)
 [[Ideas uncertain]]
#### 20180524(Sun)
- extended printcore include print_coreinfo()
  - When after simpleproof, the core was extended, print_coreinfo() caused exception.
    - because, lid L8_R10 has no cid. The lid is a literal executable. Maybe it is the reason.
    - I skip isdefined predicates. 
- in progress : pairmaker
  - and added a code to play.jl(commented out all previous code... I forgot about them...)
  - pairmakefromcore() get the every pairs and its mgus.
  - added printpvms(mhis001,chis001) for printing the (pair,vars,mgu)
    - When the pair is in single clause, vars became duplication of same vars, the mgu became duplication.
  - At this moment, I have no good insight from the mgu of the pairs...


#### 20180523(Sat)
- made a branch information_retreave for investigating it.
  0. I made a branch because this function is not clear in my mind, and may affect the main.
  1. For a proof = a resolvent, add a variable list with all leaves, and
  2. apply mgu of step to it.
  3. The result is not satisfiable. 
  4. Maybe the substitution for variables to rid has not been applied.
  5. continued.

- In master branch, I have added pairmaker to analyze the proofs.
  - Because this functions a independent originals.

- and, added print_coreinfo() for analyze all type of symbols .

#### 20180519(Sun)
- PLAN
  1) Make be able to test the solutions.
  2) Make be able to examine the progress(resolvents) of proving.

* Now, it is difficult to write tests of simpleprover.
  How can I do it?
* It seems to be unclear what is I wanted to know. Which variable's assignment is it?
* My problem is to want to know almost all proofs of the axioms.
  - It makes easy to be infinite loop. 
* Finally, the solutions are not sure.
  - I must think all over again.

*** How can I control the proofs generation.**
  - Obviously, the repeat check is incorrect. Other ways to control the proving is needed.

1. I find the reason of problem his001.cnf yesterday.
   repeat check cause such result.
   the repeat pair check shut up the application of same pair, and the behind image of -P-A+A needs such reputation.
   After I comment outed the check, intended solutions are gotten.
2. The reputation check is important to remove irrelevant resolutions.
3. Need more investigation.

4. rundata.jl pass all. 
   time.cnf had a problem. Because it had no neg conj. It still be in investigation.

**5. his001.cnf, nconj  = [Y].[-A(e,Y)], seems infinite loop. From e, no Y exists. It is a problem**

#### 20180519(Sat)
1. his001.cnf, pattern -P,-A,+A didn't browse up the tree. If add an axiom -A,-P,+A, it seems work.
   I can't find the reason yet.

#### 20180518(Fri)
1. For study mgu morphism, make serial001.cnf.
2. printmgus(,true) shows incorrect term f(y). fixed it. Caused by search and assign in origtermof() changed original term in args.
3. The whole mgus in a proof is significant of the information's point of view.

#### before 20180518
1. move the repository everything to cheapproof.
2. I studied 
 1) leval() means Inference System and Computaion System both make the proof.
 2) From a conjecture, follow a sub conjecture. It may help proof investigation. (Coq approach??)
 3) Some executable literals separates a big proof to small proofs.
   This is showed by L0[L1,L2]{L3} L3 is executable is found by having julia definition.

#### 20180513(Sum)
1. time3.cnf is a Madoka sample.
 This asked me when their grief seed were born.
 Some commented axioms have ge() literals. They cause undesirable solutions with same information.
 These sensitive results caused for my goal that get all proofs' information.
 The contralimit of simpleprover = 20 solve the problem.
 just prover didn't search enough space.

#### 20180512(Sat)
Today, How describe something more complex. not yet finished...
1. ml007.cnf remained unclear
  - some axioms changes solution questionable.
2. ml008.cnf contains fallen condition. ok
3. time2.cnf When Maho Syojo becomes Majo. good.

#### 20180507(Mon)
1. remove evsluate_lits() because not used. by yesterday's work.

#### 20180506(Sun)
1. evaluate_lit called twice. Once enough?? enough!
2. some samples according to the probability decision.
  - an ambiguous case can be determined in ml006
  - but other intensions are ignored. and reverse is in ml007
  - Final answer depends on more facts -- ml008

3. When variables declarations gone, the solutions are no sign for that... 
4. in ml006.cnf, 'not comparing' were activated, the comparing can't be used.(problem)

  - I think the proofs contained comparing may be intercepted with 'not comparing'
  - Short proof is superior than long???
  - let nsteps of simpleprover be 100, the solutions are same.
  - Something happend what I didn't intended. 
 
### 20180505(Sat)
1. added prob00[01].cnf.
  - They are problems of path finder with probability.
  - 0 has single solution, 1 has 2 type of solutions.
  - 01 proved 7 []. But all solutions are proved.
  - I used times() but it can't be evaluated. So, the def in commons.fun is not used.

2. I am considering an example of Prover with ML(analyze a picture).
  1) A fact something like Party(a;0.5) comes from ML. where a is the picture.
  2) There should be many statements with probability.
  3) Then can the prover determined the most possible statement.
  4) I need more concise examples.

  - It was necessary that the resolvent has a literal as 1>0, it should be removed and make [] if possible.

3. on writing 
  - The range 'ge(x,0.5) and lt(x,0.9)' can't describe. Because it is an and.
  - But probabilistic ambiguity is happened in ml004.cnf
  - probability calculation must be investigated more.
  - use between(x, low, high) function for 'low<=x && x<high)' practical...

### 20180504(Fri)
1. now '<common.fun' is effective.
2. friend?.cnf
   - transition rule +O(x,y),-O(y,z),+O(x,z) becomes neg conj -O(x,y),-O(y,z),-O(x,z) when I want to know y. 
   - namely, any x,z exist y (F(x,y,z) = +O(x,y) and +O(y,z) and +O(x,z))
   - for all combination of constants, -(exist x,y,z F(x,y,z)) should be correct.

3. It is hard to generate a rule from finite axioms.
   - Because axioms are incomplete.
   - It is not enough to assure a rule.
   - Then, check a rule is a better way to use the prover?
     - ??

### 20180503(Thu)
1. Last night, I started to think about eval(litera;). It will be found another page.
 - Is it important?
2. now exist-vars is not renamed.
 - printmgus() should be clearer.
3. bug fix: < in cnf file
 - because readclausefromfile() in <, interface (clss) to (clss, procs) changed.
4. review to-do list.
 1) o eval -- implemented, but not clear how to use it.
 6) o exist-vars -- experiment.
 2) PR-graph and what is a whole information of axioms
 3) probability, time and eval
 4) -P{alpha()}-Q -- proc formula
 5) A language to write a prover and to write proofs.

### 20180502(Wed)
1. made evalon effective.
 1) eval(:-(ge(12,0))) became -1. Because -true is -1.
 2) < in cnf didn't work. (NYF)

### 20180501(Tue)
I investigated PR-graph and evaluation of ground term can evaluate.

### 20180430(mon)
In data008.cnf, it may fail to retrieve all info from axioms.
It is OK. because the ignored clauses has +R-R pattern, tautology.
I modified it as make a [] for another path.

### 20180429(Sun)
'Time' is the theme of yesterday.
Have and Give relationship.
How to express the time an event occurs and the duration while a state holds.

No clear answer yet.

At last night, I began to think about probability of statement.
1) The "probability of logical connection" seems bad. Uncertain infer is not my want.
2) Then, "probability of literal" I should consider.

  a) "P(0.4; x)" means "P(x) is hold at probability 0.4". Is a good expression?


### 20180428(Sat)
In these few days, I added some primitive sample data.

 - remind 1) Time(order) may good described.
 - remind 2) Probability is difficult to write.
---
A problem(from yesterday) was printproofs1() shows too complicated mgu. 
For solving it, I added functions printmgu*(). It shows only mgu without proofs.
The last arg orig of it is a boolean. 
If it was true, it shows original variagle in mgu. (maybe x or y)
If it was false, it shows the renamed variable name. (maybe x_C1_R12 or something like that)
Sample data021.cnf is good to show how the function works.

 - remind 3) simpleprover() may have some bugs for proof maker.
---
[variable controle]
Usually, a variable in a clause is any-binded. It can be renamed.
My problem is how to get information from a set of axioms.
The exist-variable plays important role for that. (Depends on how I write formulas, too)
The exist-variable should be treated in another way.

Now, I treated variables as below.
 1) Initially, variables are renamed with cid.
 2) In a new resolvent, the variables are renamed with rid.

I called Disjoint Variable Condition(DVC) for no common variables in both parent clauses.
And keep the DVC at resolvent created timing.

The variable name is made as... 'x_cid_rid'
where, x is the original name, cid is the input clause id, rid is the resolvent id.
For removing an ambiguities, it is a way to give the name 'x_cid_rid1_rid2_rid3...', where rid_i is the all resolvent id on the proof path to this resolvent.
But it makes variable name too complicated, So I chose my way.
The ambiguity will occur, a clause was used twice in different proof steps of a resolvent. And some variables remained in the resolvent, then it has the same variables, but they should have different variable name in this way.