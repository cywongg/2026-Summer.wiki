~~~
In this context, yes, ×\times almost certainly means Cartesian product.

If your instructor meant ordinary set operations, they would use symbols like:

∪\cup for union
∩\cap for intersection
∖\setminus for difference

The symbol

Q1=Q0×{Q0}Q_1 = Q_0 \times \{Q_0\}

is standard notation for the Cartesian product.

That's actually why the later parts make sense:

Q2=Q1×{{Q1}}Q_2 = Q_1 \times \{\{Q_1\}\}

and

Q3=Q2×{Q2}.Q_3 = Q_2 \times \{Q_2\}.

These definitions are recursively building more complicated objects from Cartesian products.

A quick sanity check:

Q0={7}Q_0=\{7\}

has one element.

If ×\times means Cartesian product,

Q1={7}×{{7}}={(7,{7})}Q_1=\{7\}\times\{\{7\}\} = \{(7,\{7\})\}

which also has one element.

Then

∣Q2∣=∣Q1∣⋅∣{{Q1}}∣=1,|Q_2|=|Q_1|\cdot |\{\{Q_1\}\}|=1,

and similarly Q3Q_3 has one element.

That leads naturally to

∣Q0∪Q1∪Q2∪Q3∣=1+1+1+1=4,|Q_0\cup Q_1\cup Q_2\cup Q_3| =1+1+1+1=4,

provided the elements are distinct.

This is clearly what the question is designed to test.

If you're still worried, you can make your justification less dependent on writing out the actual ordered pairs:

Since \(Q_1=Q_0\times\{Q_0\}\), \(Q_2=Q_1\times\{\{Q_1\}\}\), and \(Q_3=Q_2\times\{Q_2\}\), each set is defined using a Cartesian product. Therefore

\[
|Q_1|=|Q_0||\{Q_0\}|=1,
\quad
|Q_2|=|Q_1||\{\{Q_1\}\}|=1,
\quad
|Q_3|=|Q_2||\{Q_2\}|=1.
\]


This avoids needing to discuss the exact structure of the ordered pairs.

So I'd be confident that your interpretation of Q1Q_1 as {(7,{7})}\{(7,\{7\})\} is correct.
~~~