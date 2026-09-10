~~~
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%  DO NOT MODIFY FROM HERE  %%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\documentclass[11pt]{article}

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%  FILL IN THE FOLLOWING  %%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

\newcommand{\name}{YOUR NAME HERE} % Name here
\newcommand{\email}{YOUR PENN EMAIL HERE} % Email here


%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%  DO NOT MODIFY BELOW THIS LINE  %%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

\usepackage{etoolbox}
\usepackage[letterpaper,margin=1in]{geometry}
\usepackage[parfill]{parskip}
\usepackage{amsmath,amssymb,graphicx}
\usepackage{fancyhdr}
\usepackage{enumerate}
\usepackage{xcolor}
\usepackage{tikz}

\setlength{\headheight}{14pt}
\renewcommand{\baselinestretch}{1.3}
\pagestyle{fancyplain}
\fancyfoot{}
\fancyhead[L]{Homework \HomeworkNo{}}
\fancyhead[C]{CIT 592}
\fancyhead[R]{\thepage}
\renewcommand{\headrulewidth}{0pt}
\setlength{\headheight}{14pt}
\setlength{\headsep}{12pt}
\setlength{\footskip}{4.1pt}

\fancypagestyle{firstpage}{
  \fancyhead{}
  \fancyfoot{}
}

\newcommand{\adj}{{-}}

\newcommand{\sol}{\bigskip\textbf{Solution.}\qquad\qquad}
\newcommand{\problembreak}{\bigskip\hrule\bigskip}
\newcommand{\points}[1]{\textbf{[#1 pts]}}
\newcommand{\course}{MCIT 5920 Fall 2026}
\newcommand{\HomeworkNo}{3}

\begin{document}
    \thispagestyle{firstpage}
    \begin{center}
        {\Large \course \hfill Homework \HomeworkNo}\\[20pt]{\name}\\
        {\email}
    \end{center}
    
    \vspace*{2cm} \problembreak \vspace*{2cm}
    
    \begin{enumerate}
        [\bf 1.]
          \setlength\itemsep{10pt}
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%  TO HERE  %%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 1  %%%
%%%%%%%%%%%%%%%%%%%%
  
\item \points{10} 
{
	How many solutions are there to the equation
\[
x_1+x_2+x_3+x_4+x_5+x_6+x_7 = 721
\]
such that each $x_i$, for $1\leq i\leq 7$, is a positive odd integer?
}

\sol {

For each $x_i$, where $1\leq i\leq 7$, is a positive odd integer, by rule of thumb, $x_i = 2y+1$ , where $y \ge 0$

Substitute this to the given equation,
$(2y+1) + (2y+1) + (2y+1)+ (2y+1)+ (2y+1)+ (2y+1)+ (2y+1) = 721$


}

\bigskip

\bigskip



%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 2  %%%
%%%%%%%%%%%%%%%%%%%%

\item \points{10} 
{
Consider the following statement:
\begin{quote}
There exist integers $a$ and $c$ such that for all integers $x$,
if $x\geq a$, then $x^2<c x$.
\end{quote}

Disprove this statement.

\textbf{Hint:} First write the logical negation of the statement, and then
prove this negation.
}

\sol{

Logical negation of the statement: 

TODO: check if i can say this or should cite some other places 


$\neg (\exists a \in \mathbb{Z} \exists c \in \mathbb{Z} \forall x \in \mathbb{Z} , (x\ge a \rightarrow x^{2} < cx))$

= $\forall a \in \mathbb{Z}  \forall c \in \mathbb{Z} \exists x \in \mathbb{Z}  \neg (x\ge a \rightarrow x^{2} < cx) $

Given P $\rightarrow$ Q = P $\land \neg Q$

= $\forall a \in \mathbb{Z}  \forall c \in \mathbb{Z} \exists x \in \mathbb{Z}   (x\ge a \land x^{2} \ge cx )$


}

\bigskip

\bigskip



%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 3  %%%
%%%%%%%%%%%%%%%%%%%%

\item\points{10}
{
Let $x,y$ be two integers. Consider the following implication:
\begin{quote}
If $x+y=xy$, then both $x$ and $y$ are even.
\end{quote}

Write down the contrapositive of this implication and then prove the
contrapositive using a proof by contradiction.
}



\sol {


Contrapositive of the statement: 

If negation of (both x and y are even), then $x+y \neq xy$

By De Morgan's rule, negation of both x and y are even, equals, x is odd or y is odd.


Assume that x is odd or y is odd, and suppose for contradiction that x+y=xy.

$x+y = xy$

$x+y-xy = 0$

$x+y-xy+1 = 1$

Assume x is odd:
case 1: y is even
odd + even = odd
odd * even = even

x+y=xy is not true 

case 2: y is odd
odd + odd = even
odd * odd = odd

x+y=xy is not true 


}


\bigskip

\bigskip


%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 4  %%%
%%%%%%%%%%%%%%%%%%%%

\item\points{10}
{
Using truth tables, \emph{prove or disprove} each of the following logical
equivalences.

Please make a separate column in your truth table for each intermediate
logical expression. You should also clearly state whether each proposed
logical equivalence is true or false.

\begin{enumerate}[(a)]

\item
\[
p\Rightarrow(q\Rightarrow r)
\equiv
((\neg p\Rightarrow\neg q)\Rightarrow\neg r)
\]

\item
\[
\neg((p\Rightarrow q)\land\neg r)
\equiv
(\neg(p\Rightarrow q)\lor r)
\]

\end{enumerate} 




\sol {

\begin{enumerate}
    \item YOUR SOLUTION TO (a) HERE
    
    \[ \begin{array}{ccc|c|c||c|c|c|c|c} p & q & r & q\Rightarrow r & p\Rightarrow(q\Rightarrow r) & \neg p & \neg q & (\neg p\Rightarrow\neg q) & \neg r & ((\neg p\Rightarrow\neg q)\Rightarrow\neg r) \\ \hline T&T&T&&&&&&&\\ T&T&F&&&&&&&\\ T&F&T&&&&&&&\\ T&F&F&&&&&&&\\ F&T&T&&&&&&&\\ F&T&F&&&&&&&\\ F&F&T&&&&&&&\\ F&F&F&&&&&&& \end{array} \]
    \item YOUR SOLUTION TO (b) HERE
\end{enumerate}}
}


\bigskip

\bigskip


%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 5  %%%
%%%%%%%%%%%%%%%%%%%%

\item\points{10} 
{
 In how many ways can we assign $36$ distinguishable TAs to $9$
distinguishable teams of $4$ TAs each?

The TAs and the teams are distinguishable (for example, they have
different names), but the order of the TAs within a team does not matter.
}
   


\sol {

Since all of the TAs and teams are distinguishable, we will not use stars and bars.

Within 36 distinguishable TAs, we want to choose 4 TAs, it will be

$\binom{36}{4} \cdot \binom{32}{4}  \cdot \binom{28}{4} \cdot \cdots $
TODO - how am i support to handle this? 

}

\bigskip

\bigskip


\end{enumerate}
\end{document}
~~~