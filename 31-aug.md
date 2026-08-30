~~~
\documentclass[11pt]{article} %DO NOT MODIFY THIS LINE

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%  FILL IN THE FOLLOWING  %%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

\newcommand{\name}{Cho Yi Wong, Joey} % Name here
\newcommand{\email}{jcywong@engineering.upenn.edu} % Email here

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%  DO NOT MODIFY FROM HERE  %%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%


\usepackage{etoolbox}
\usepackage[letterpaper,margin=1in]{geometry}
\usepackage[parfill]{parskip}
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
\fancyhead[C]{MCIT 5920}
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
\newcommand{\HomeworkNo}{1}

\begin{document}
    \thispagestyle{firstpage}
    \begin{center}
        {\Large \course \hfill Homework \HomeworkNo}\\[20pt]\mbox{\name}\\ \mbox{\email}\hfill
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
  
\item\points{10}
Aliens are planning to attack $n \geq 3$ cities using the following devious methods:
(1) installing fake cell towers,
(2) deploying bird-like spy drones,
(3) dropping frogs in the parks, and
(4) conducting UFO fly-by's. The aliens have already decided that City $A$ will be targeted with the first two methods, while Cities $B$ and $C$ will be subjected to exactly two of the four methods. For the remaining cities, each city may be attacked by any subset (possibly empty) of the four methods.

How many distinct attack plans can the aliens devise for these $n$ cities?

\sol

The number of distinct attack plan for City A: 1, because City A will only be targeted with the first two methods, which is 1 distinct attack plan - (1) installing fake cell towers, and (2) deploying bird-like spy drones

The number of distinct attack plan for City B: $\binom{4}{2}=6$ , because 6 possibilities from choosing 2 options from 4 options.
For example, 
(1)method 1 and method 2 (2)method 2 and method 3 (3)method 3 and method 4 (4)method 1 and method 4 (5) method 1 and method 3 (6) method 2 and method 4


The number of distinct attack plan for City C: 6, because 6 possibilities from choosing 2 options from 4 options

The number of distinct attack plan for any of the remaining cities: 16
When choosing 0 item: 1 possibility, which is to choose nothing 
When choosing 1 item: 4C1 = 4
When choosing 2 item: 4C2 = 6
When choosing 3 item: 4C3 = 4
When choosing 4 item: 4C4 = 1


The number of remaining cities = n-3

By multiplication rule, the total number of distinct attack plans the aliens can devise is:

$(n-3)^{16} \times 6 \times 6 \times 1$

\newpage



%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 2  %%%
%%%%%%%%%%%%%%%%%%%%

\item\points{10}
For any two integers $m\in\mathbb{Z}$ and $n\in\mathbb{N}$ prove that
\begin{enumerate}
    \item If $m$ is odd and $n$ is odd then $m-2^n$ is odd.
    \item If $m$ is even and $n$ is odd then $(m+1)^2n-m(n-1)^2$ is odd.
\end{enumerate}
You can (but do not necessarily have to) use the rules of thumb in lecture and those for multiplication proved in Solved Problem below.
    
\sol
\begin{enumerate}
    \item Since n is odd, by rule of thumb, $2^{n}$  is even.
    By rule of thumb, odd - even is odd. 
    \item 
    Given m is even, (m + 1) is odd. 
    By rule of thumb, odd * odd is odd, so $(m+1)^2$ is odd.
    By rule of thumb, odd * odd is odd, since  $(m+1)^2$ is odd and n is odd, $(m+1)^2$ * n is odd.
    Since n is odd, odd - 1 is even, so (n-1) is even. By rule of thumb, $(n-1)^2$ is even. Even * even = even.
    so by rule of thumb, odd - even = odd. 
    
\end{enumerate}




\newpage



%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 3  %%%
%%%%%%%%%%%%%%%%%%%%

\item\points{10}
The city of Ploie\c{s}ti has 25 recycling points. The recycling points are distinguishable and numbered from 1 to 25. Hoping to get reelected, but having a shortage of recycling bins Mayor Val decides to place:
\begin{enumerate}
\item At each recycling point numbered from 1 to 8 a bin for plastic, \emph{or} one for paper.
\item At each recycling point numbered from 9 to 13 a bin for glass, \emph{or} one for paper.
\item At each recycling point numbered from 14 to 19 a bin for plastic, \emph{or} one for glass \emph{or} one for paper.
\item At each recycling point numbered from 20 to 25 a sign that says
``Vote Val (the Best Recycler) for Mayor''.
\end{enumerate}

How many distinct recycling landscapes can Ploie\c{s}ti possibly have?

\sol

by multiplication rules , $2^8$ + $2^{(13-9+1)}$ + $2^{(19-14+1)}$


\newpage


%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 4  %%%
%%%%%%%%%%%%%%%%%%%%

\item\points{10}
Prove that for all integers $x,y$, if $x$ and $y$ are both odd,
then $x^2 - y^2$ is divisible by 8.

\sol

odd * odd = odd.
Any odd number mod 8 has remainder 1.

This is applicable to both $x^2$ and $y^2$
So $x^2$ - $y^2$ equals 0.
Hence,  $x^2$ - $y^2$ is divisible by 8.

\newpage

%%%%%%%%%%%%%%%%%%%%
%%%  PROBLEM 5  %%%
%%%%%%%%%%%%%%%%%%%%

\item\points{10}
Calculate the following parts and justify your answer.
\begin{enumerate}
        \item Let $A_0=\emptyset$, $A_1=A_0\cup\{\{A_0\}\}$,
$A_2=A_1\cup\{A_1\}$, $A_3=A_2\cup\{A_2\}$. 
Calculate $|A_0\cup A_1\cup A_2\cup A_3|$. Justify your answer.
        \item Let $Q_0=\{7\}$, $Q_1=Q_0\times\{Q_0\}$,
$Q_2=Q_1\times\{\{Q_1\}\}$, $Q_3=Q_2\times\{Q_2\}$. 
Calculate $|Q_0\cup Q_1\cup Q_2\cup Q_3|$. Justify your answer.
\end{enumerate}


\sol
\begin{enumerate}
    \item  $|A_0\cup A_1\cup A_2\cup A_3|$ is 3. 
    \[ A_0=\varnothing \] \[ A_1=\{\{\varnothing\}\} \] \[ A_2=\{\{\varnothing\},\{\{\varnothing\}\}\} \] \[ A_3= \left\{ \{\varnothing\}, \{\{\varnothing\}\}, \{\{\varnothing\},\{\{\varnothing\}\}\} \right\} \] Since $A_0\subseteq A_1\subseteq A_2\subseteq A_3$, \[ A_0\cup A_1\cup A_2\cup A_3=A_3. \] Hence, \[ \left|A_0\cup A_1\cup A_2\cup A_3\right| = |A_3| = 3. \]
    \item \[ Q_0=\{7\} \] \[ Q_1=Q_0\times\{Q_0\} =\{7\}\times\{\{7\}\} =\{(7,\{7\})\} \] \[ Q_2=Q_1\times\{\{Q_1\}\} = \{(7,\{7\})\} \times \left\{ \{(7,\{7\})\} \right\} \] \[ = \left\{ \left( (7,\{7\}), \{(7,\{7\})\} \right) \right\} \] \[ Q_3=Q_2\times\{Q_2\} \] \[ = \left\{ \left( (7,\{7\}), \{(7,\{7\})\} \right) \right\} \times \left\{ \left\{ \left( (7,\{7\}), \{(7,\{7\})\} \right) \right\} \right\} \] \[ = \left\{ \left( \left( (7,\{7\}), \{(7,\{7\})\} \right), \left\{ \left( (7,\{7\}), \{(7,\{7\})\} \right) \right\} \right) \right\} \]
\end{enumerate}


\end{enumerate}
\end{document}


~~~