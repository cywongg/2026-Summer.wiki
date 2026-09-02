~~~
* A useful rule of thumb is: The most important constraints often suggest the best counting perspective.  Not always, but very often. Consider these examples:
•	Constraint	•	Natural Perspective
•	Each child used exactly once	•	Count by child/family
•	Each seat filled exactly once	•	Count by seat
•	Each team must have 1 member from each department	•	Count by department
•	Each row must have one of each colour	•	Count by colour
•	Each object must be matched to a unique destination	•	Count by object or destination
	•	Notice the pattern: Count from the side where the constraint becomes automatic.  In your problem: Row perspective
    * Need to remember who has been used.
    * Need to track remaining children.
    * Choices change every row.
* The constraint creates bookkeeping. Family perspective
    * Assign each family's children to rows.
    * "Used exactly once" is automatically enforced.
    * No need to track leftovers.
* The constraint disappears. That's why it felt cleaner. A deeper way to think about combinatorics interviews is: Level 1 "Is this permutation or combination?" Level 2 "What am I counting?" Level 3 "Which perspective absorbs the constraints?" The strongest candidates often spend most of their time at Level 3. For example, if an interviewer gives you a complicated grid problem and after 30 seconds you find yourself saying: "I need to keep track of lots of remaining possibilities."  that is often a signal to pause and ask: "Am I counting from the wrong perspective?"  That's exactly what happened here. So I'd say the lesson isn't: Family problems → count by family.  The more general lesson is: Look for the perspective where the main constraint becomes automatic rather than something you must remember.  To test whether you've internalised this idea, imagine a different problem: 10 employees must be assigned to 10 projects, and each employee gets exactly one project.  Would the "used exactly once" constraint naturally make you think from the employee side or the project side, and why?

~~~

3. [10 pts] Let p and q be the following propositions p: Chocolate is the best ice cream flavor
q: Nikhila only eats chocolate ice cream
Furthermore, let Likes(x,y) denote the statement that person x likes flavor y. For example, Likes(P etros, V anilla) denotes the statement “Petros likes Vanilla”.
Express the following propositions only using p, q, the Likes statement, and logical operators, variables, and universal/existential quantifiers. Note that justification is not necessary.
(a) If Nikhila eats ice cream flavors other than chocolate, then chocolate is not the best ice cream flavor.
(b) Chocolate is the best ice cream flavor, but Nikhila does not only eat chocolate ice cream.
(c) Somebody likes Strawberry.
(d) Everybody likes Vanilla or Chocolate
(e) It is necessary that chocolate be the best ice cream flavor for Nikhila to only eat chocolate ice cream.
(f) No matter what the flavor is, somebody likes it

5. [10 pts] Let A, B, C be three finite sets.
(a) ProvethatifA⊆C andB⊆C thenA∪B⊆C. (b) ProvethatifA⊆BandA⊆CthenA⊆B∩C



4. [10 pts] To cheer up your friend who caught cyclosporiasis, you decide to put together and send them a box of chocolates! Let j, k, l, m be naturalnumberssuchthat1≤k≤jand1≤2l≤m. Youhavea total of j dark chocolates and m milk chocolates for you to choose from. All of the chocolates (even the same type) have different fillings and are therefore all distinguishable. However, you remember that l of the milk chocolates have nuts inside of them and that your friend isn’t the biggest fan of nuts with milk chocolate. Thus, you decide to include at most one of these l milk chocolates with nuts (yes, you can include none). How many different chocolate boxes can choose you form consisting of exactly k dark chocolates and l milk chocolates? For full credit, your answer must be in closed form

Actually, no. The reason is subtle.

Let's focus on the "exactly one nut chocolate chosen" case.

You have:

ll nut milk chocolates.
m−lm-l non-nut milk chocolates.
Need ll milk chocolates total.
Exactly one of them contains nuts.

If you first choose the nut chocolate:

(l1),\binom{l}{1},

then there are still m−lm-l non-nut chocolates available. None of those have been touched.

You still need l−1l-1 more chocolates, all from those m−lm-l non-nut chocolates:

(m−ll−1).\binom{m-l}{l-1}.

So the count is

(l1)(m−ll−1).\binom{l}{1}\binom{m-l}{l-1}.

Your reasoning

one is already taken and that one won't be taken anymore

would only justify replacing mm by m−1m-1 if you were choosing from all milk chocolates after selecting the first one.

For example, if there were mm chocolates total and you chose one arbitrary chocolate first, then the remaining pool would indeed have size m−1m-1.

But here, after choosing the nut chocolate, the remaining selections are restricted to the non-nut chocolates only, whose number is still

m−l.m-l.

The chosen nut chocolate was never part of that pool.

A concrete example often makes this obvious.

Suppose

m=10,l=2.m=10,\qquad l=2.

Then:

2 milk chocolates have nuts.
8 milk chocolates do not have nuts.

To choose exactly 2 milk chocolates with at most one nut chocolate:

Case 2: exactly one nut chocolate

choose 1 of the 2 nut chocolates;
choose 1 of the 8 non-nut chocolates.

Count:

(21)(81)=16.\binom{2}{1}\binom{8}{1}=16.

If you used your formula:

(21)(71)=14,\binom{2}{1}\binom{7}{1}=14,

you would be missing two valid choices. The non-nut pool still has 8 chocolates available, not 7.

So the correct term is

(l1)(m−ll−1)\boxed{\binom{l}{1}\binom{m-l}{l-1}}

not

(l1)(m−l−1l−1).\binom{l}{1}\binom{m-l-1}{l-1}.

The key idea: choosing a nut chocolate does not reduce the number of non-nut chocolates available.


