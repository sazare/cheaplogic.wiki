What what what?[20180530]

1. In test, let it clear to check proof(s) or core
2. Ground plan
    - A usecase: ML makes 'P(x,p)' where P is a tag,  x is a image, p is the probability of x is P. It is the facts.
    - Then what our prover can do from them. (ml*.cnf are tries)
    - Facts, hypsesis, working conjecture are I imagined.
    - Facts may be unit and ground clauses. Hyposesis is general clauses. Conjecture may unit or not.
    - Finiteness: The numbrer of Facts are finite. But the universal-quantified statement say what??
       Any variable x says over the facts. It want to say too much. 
       We may infer a universal statements from such facts. 
       In practice almost case, from such facts,  such hyposesis can't be proved if it may be true, because the facts dosen't have all cases as facts. 
       It is theoretical limit, practical limit? It is the real.
       Then, how can I treat our universal statements.***
3. How to stop provings. And continuation, and with many threads.
4. What is better mgu/substitutions representation?
    - now, [t]. Implicit [v]. Other way, {v/t }
5. dvcresolution, if the parents are same(and different literals), one of them should be renamed.
    - It seems be I didn't do it.
    - the variables of a resolvent is renamed with rid. While I didn't remain the sigma for it.
       - it may be in sufficient for retreive the information of a proof.
 6. Background be clearer.
   - A resolvent is determined by a pair <L1;L2>.
   - A pair is equivalent to mgu of it.
   - A proof is a sequence of the pairs, namely mgus.
   - mgu is a procedural representaion, the pair is a opposit counter part.
   - ground literal execution
     C,L -> C  when L == false
     C,L -> T  when L == true
     C,L -> C,L  otherwise
7.  Investigating loop, [-P,+P] pattern should cause self resolution.
     But the proof was start from a neg conj, it may be difficult [-P,+P] with directly itself.
     Because neg conj firstly resolved it.   I will find a exsample.
8. The information of a proof seems apply the mgu of the proof to a vector of variables(maybe Caplitaled)
     But, it doesn't work because 5.
9. Investigate the graphs!
     <L,L> => [L] is directed. 
     loops and branches are differenct face of same thing??? (not)
10. A proof structure level0(prop) includes level1(pred) proofs with mgu-exist constraint.
11. +P(a) and -P(b) can't be unifiable. But -P=+P style introduces a general form of P(x),
     <+P(x),-P(b)> = {x<-b}, <-P(x),+P(a)>={x<-a} then {x<-a}*{x<-b} cause a fail.
     This can show the reason of unification fail.
12. x_C1R20 is for human. What can be done?
13. How can binded variables manipulate better?
      - the x should be useless.
      - quantified variables a name for a space. What operations are possible???
15.   When I changed the conjecture a little, the proofs will change.
      - By this method, I may test the axioms. -- very interesting.
16.  Stopper of prover.
       - What metrics is suite for stop of proving.
       - The number of contradictions made.
       - The number of resolution made.
       - Some thing like a cuvorage of all proofs already made.
17. What can I write tests for provers.
       - This is same for investigate the prover algorithms.
       

Now
*** C,C pattern resolution is incorrect.
*** resolvent's variable rename's sigma is not remained, causes the infrmation  of the proof is disconnected.
 