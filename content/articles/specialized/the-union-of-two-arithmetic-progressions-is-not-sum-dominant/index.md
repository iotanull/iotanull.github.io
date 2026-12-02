---
title: "The Union of Two Arithmetic Progressions Is Not Sum-Dominant"
date: 2026-12-02T00:00:00+03:30
description: "A proposed proof of Chu’s conjecture for finite arithmetic progressions over the reals."
articleType: "specialized"
math: true
topics: ["Mathematics", "Additive Combinatorics"]
manuscript: "chu-manuscript.pdf"
citation: "IO. The Union of Two Arithmetic Progressions Is Not Sum-Dominant. Manuscript, 2026. https://iotanull.github.io/articles/the-union-of-two-arithmetic-progressions-is-not-sum-dominant/"
bibtex: |
  @unpublished{io2026chu,
    author = {{IO}},
    title  = {The Union of Two Arithmetic Progressions Is Not Sum-Dominant},
    year   = {2026},
    note   = {Manuscript},
    url    = {https://iotanull.github.io/articles/the-union-of-two-arithmetic-progressions-is-not-sum-dominant/}
  }
---

<section class="abstract" aria-labelledby="abstract-title">
<h2 id="abstract-title">Abstract</h2>
<p>We prove Chu's conjecture that the union <span>$A$</span> of two finite arithmetic progressions satisfies <span>$\lvert A+A\rvert \le\lvert A-A\rvert $</span>. For coprime integer steps, an exact counting identity reduces the comparison to the points where the two pure difference progressions intersect outside a normalized mixed sumset. We bound this loss by mixed differences beyond that sumset that avoid the pure components, together with a pure-sum overlap term. Residue classes handle the remaining integer steps, and a finite rational linear model gives the real case.</p>

</section>

<h2 id="introduction">1. Introduction</h2>

<p>For finite sets <span>$X,Y\subset\mathbb{R}$</span>, write <span>$X\pm Y=\{x\pm y:x\in X,\ y\in Y\}$</span>. A finite set <span>$A$</span> is sum-dominant if <span>$\lvert A+A\rvert &gt;\lvert A-A\rvert $</span>. Chu conjectured in the setting of nonnegative integers that a union of two arithmetic progressions cannot be sum-dominant <a href="#ref-chu2019">[1, Conjecture&nbsp;17]</a>. He later proved the equal-step case over the reals <a href="#ref-chu2020">[2, Theorem&nbsp;1.1]</a>. Kumar, Mohan, and Pandey proved the case of strictly separated progressions and treated progressions with overlapping ranges under several additional hypotheses <a href="#ref-kmp2026">[3, Theorems&nbsp;1 and&nbsp;2]</a>. We prove the full inequality.</p>

<p><strong id="thm-main">Theorem 1.</strong> If <span>$A$</span> is the union of two finite arithmetic progressions in <span>$\mathbb{R}$</span>, then <span>$\lvert A+A\rvert \le\lvert A-A\rvert $</span>.</p>

<p>The central estimate is Proposition&nbsp;<a href="#prop-comp">3</a>. When the step sizes are coprime, the intersection of the two pure difference progressions lies in one residue class modulo the product of the steps. At small center displacement, the two endpoints of that intersection are the only possible losses in the mixed sumset. If both are lost, a crossed pair of CRT representatives supplies an overlap on the sum side. At larger displacements we assign the losses to distinct mixed differences beyond the mixed sumset's upper endpoint.</p>

<h2 id="an-exact-counting-identity">2. An exact counting identity</h2>

<p>Write <span>$[l,u]_{\mathbb{Z}}=[l,u]\cap\mathbb{Z}$</span>, where <span>$[l,u]$</span> without the subscript denotes the real interval. Translation and scaling by a nonzero factor preserve both cardinalities. We can therefore use the form <span>$X=a[0,N]_{\mathbb{Z}}$</span>, <span>$Y=h+b[0,M]_{\mathbb{Z}}$</span>, and <span>$A=X\cup Y$</span>, where <span>$a,b&gt;0$</span>, <span>$N,M\in\mathbb{Z}_{\ge0}$</span>, and <span>$h\in\mathbb{R}$</span>. A singleton can be written with any positive step. If a progression is empty, the result follows because a single progression is symmetric about its center and reflection takes its sums to a translate of its differences. The empty union gives equality.</p>

<p>Set</p>

<div>$$S=a[0,N]_{\mathbb{Z}}+b[0,M]_{\mathbb{Z}},\qquad U=aN,\quad V=bM,\quad H=U+V.$$</div>

<div>$$\begin{aligned}e&amp;=h+V, &amp; d&amp;=2e-H=2h+V-U,\\
P&amp;=-h+a[0,2N]_{\mathbb{Z}}, &amp; Q&amp;=h+b[0,2M]_{\mathbb{Z}}=e+b[-M,M]_{\mathbb{Z}},\\
R&amp;=P+d=e+a[-N,N]_{\mathbb{Z}}. &amp;&amp;\end{aligned}$$</div>

<p>The mixed sumset <span>$S$</span> is symmetric under <span>$x\mapsto H-x$</span>. Substitution gives</p>

<div id="eq-unions">$$\begin{aligned}
(A+A)-h &amp;= S\cup P\cup Q,\\
(A-A)+e &amp;= S\cup(S+d)\cup R\cup Q .
\end{aligned}\tag{1}$$</div>

<p>For the second equality, <span>$(X-Y)+e=S$</span> follows by reversing the index in <span>$Y$</span>, and <span>$(Y-X)+e=2e-S=S+d$</span>.</p>

<p><strong id="lem-identity">Lemma 2.</strong> With <span>$T=(S+d)\setminus S$</span>, <span>$D=(R\cap Q)\setminus S$</span>, and <span>$E_0=(P\cap Q)\setminus S$</span>, one has</p>

<div>$$\lvert A-A\rvert -\lvert A+A\rvert =\lvert T\setminus(R\cup Q)\rvert -\lvert D\rvert +\lvert E_0\rvert .$$</div>

<p><em>Proof.</em> Put <span>$F=S\cup P$</span>, <span>$G=S\cup Q$</span>. The two unions in <a href="#eq-unions">(1)</a> are <span>$F\cup G$</span> and <span>$(F+d)\cup G$</span>, so the defect is <span>$\lvert F\cap G\rvert -\lvert (F+d)\cap G\rvert $</span>. The first intersection has size <span>$\lvert S\rvert +\lvert E_0\rvert $</span>. Split the second intersection according to membership in <span>$S$</span> and in <span>$S+d$</span>. The part in both is <span>$S\cap(S+d)$</span>. The part only in <span>$S$</span> is <span>$R\cap (S\setminus(S+d))$</span>, whose size is <span>$\lvert R\cap T\rvert $</span> by reflection about <span>$e$</span>. This reflection fixes <span>$R$</span> and swaps <span>$S$</span> and <span>$S+d$</span>. The part only in <span>$S+d$</span> is <span>$Q\cap T$</span>. The part in neither is <span>$(R\cap Q)\setminus(S\cup(S+d))$</span>. Subtracting these four counts gives the formula, since the overlap <span>$R\cap Q\cap T$</span> and the last part together partition <span>$D$</span>. <span aria-label="End of proof">□</span></p>

<h2 id="coprime-integer-steps">3. Coprime integer steps</h2>

<p>In this section <span>$a,b$</span> are coprime positive integers and <span>$h\in\mathbb{Z}$</span>. The reflection <span>$x\mapsto U-x$</span> fixes <span>$X$</span> as a set and changes the starting point of <span>$Y$</span> to <span>$U-h-V$</span>, with the same step <span>$b$</span>. It changes <span>$d$</span> to <span>$-d$</span>. To prove the inequality for <span>$A$</span> we may thus assume <span>$d\ge0$</span>. Define</p>

<div>$$C_{\mathrm{out}}=\bigl((S+d)\setminus(R\cup Q)\bigr)\cap(H,\infty).$$</div>

<p>Every point of <span>$C_{\mathrm{out}}$</span> belongs to <span>$T\setminus(R\cup Q)$</span>.</p>

<p><strong id="prop-comp">Proposition 3.</strong> For the coprime integer parameters above with <span>$d\ge0$</span>,</p>

<div>$$\lvert D\rvert \le \lvert C_{\mathrm{out}}\rvert +\lvert E_0\rvert .$$</div>

<p>Consequently <span>$\lvert A+A\rvert \le\lvert A-A\rvert $</span>.</p>

<h3 id="the-mixed-residue-classes">3.1. The mixed residue classes</h3>

<p>Set <span>$L=ab$</span> and <span>$K=\min\{\lfloor N/b\rfloor,\lfloor M/a\rfloor\}$</span>. Then</p>

<div id="eq-common">$$R\cap Q=e+L[-K,K]_{\mathbb{Z}}.\tag{2}$$</div>

<p>When <span>$K\ge1$</span>, all residue classes modulo <span>$L$</span> meet <span>$S$</span>. For any integer <span>$z$</span>, there are unique <span>$0\le i_z&lt;b$</span>, <span>$0\le j_z&lt;a$</span> such that <span>$ai_z+bj_z\equiv z\pmod L$</span>, by the Chinese remainder theorem. Put <span>$\mu(z)=ai_z+bj_z$</span> and <span>$\Gamma=a\mathbb{Z}_{\ge0}+b\mathbb{Z}_{\ge0}$</span>. The portion of <span>$\Gamma$</span> in this class consists of <span>$\mu(z)+kL$</span> for <span>$k\in\mathbb{Z}_{\ge0}$</span>, since the two indices in a representation are <span>$i_z+bI$</span> and <span>$j_z+aJ$</span> with <span>$I,J\ge0$</span>. We have <span>$\mu(z)\le 2L-a-b$</span>. If <span>$z&lt;\mu(z)$</span>, the congruence forces <span>$z\le\mu(z)-L\le L-a-b$</span>. Hence every integer greater than <span>$L-a-b$</span> belongs to <span>$\Gamma$</span>.</p>

<p>In <span>$S$</span>, the same indices range over</p>

<div>$$0\le I\le\left\lfloor\frac{N-i_z}{b}\right\rfloor,\qquad
0\le J\le\left\lfloor\frac{M-j_z}{a}\right\rfloor .$$</div>

<p>For <span>$K\ge1$</span> both ranges are nonempty and <span>$I+J$</span> fills an integer interval starting at zero. Thus the class in <span>$S$</span> runs without gaps at spacing <span>$L$</span> from <span>$\mu(z)$</span> to <span>$H-\mu(H-z)$</span>, where the last endpoint follows by symmetry. In particular,</p>

<div id="eq-membership">$$z\in S\quad\Longleftrightarrow\quad z,\ H-z\in\Gamma
\qquad (K\ge1).\tag{3}$$</div>

<h3 id="the-top-point-and-the-unit-step-case">3.2. The top point and the unit-step case</h3>

<p>If <span>$d=0$</span>, then <span>$P=R$</span> and <span>$D=E_0$</span>. Henceforth take <span>$d&gt;0$</span>. Whenever <span>$D\ne\varnothing$</span>, <span>$2e=H+d$</span> is in <span>$C_{\mathrm{out}}$</span>. Indeed, <span>$H\in S$</span>, and if <span>$2e\in R$</span>, then <span>$e\in a[0,N]_{\mathbb{Z}}$</span>. Every <span>$e+jL$</span> with <span>$-K\le j\le0$</span> would belong to <span>$a[0,N]_{\mathbb{Z}}$</span> because <span>$e\ge H/2\ge KL$</span> and <span>$a\mid L$</span>. For <span>$0\le j\le K$</span> we could write <span>$e+jL$</span> as <span>$e\in a[0,N]_{\mathbb{Z}}$</span> plus <span>$jL\in b[0,M]_{\mathbb{Z}}$</span>. This would put all of <a href="#eq-common">(2)</a> in <span>$S$</span>. If <span>$2e\in Q$</span>, the argument exchanges the summands of <span>$S$</span>. This proves the claim about the top point. It also proves the proposition when <span>$\lvert D\rvert \le1$</span>, including <span>$K=0$</span>.</p>

<p>For the remaining cases <span>$K\ge1$</span>, let</p>

<div>$$U_*=U-KL,\qquad V_*=V-KL,\qquad
c=e-KL=\frac{U_*+V_*+d}{2},\qquad
w=H-e-KL=c-d .$$</div>

<p>Thus <span>$c\ge0$</span> and <span>$w\ge-d/2$</span>. For every <span>$0\le j\le 2K$</span>, <span>$jL\in S$</span> because <span>$j$</span> is a sum of two nonnegative integers at most <span>$K$</span>. More generally, if <span>$t\in S$</span> and <span>$0\le t&lt;d$</span>, symmetry of <span>$S$</span> implies</p>

<div id="eq-witness">$$2e-t\in (S+d)\cap(H,\infty).\tag{4}$$</div>

<p>It belongs to <span>$C_{\mathrm{out}}$</span> exactly when <span>$e-t$</span> is in neither <span>$a[-N,N]_{\mathbb{Z}}$</span> nor <span>$b[-M,M]_{\mathbb{Z}}$</span>.</p>

<p>If <span>$a=1$</span>, then <span>$N\ge b$</span> and the integer intervals <span>$bj+[0,N]_{\mathbb{Z}}$</span>, <span>$0\le j\le M$</span>, fill <span>$S=[0,H]_{\mathbb{Z}}$</span>. If <span>$b=1$</span> the same conclusion follows by exchanging the summands. A missing point <span>$x=e+KL-jL$</span> of <a href="#eq-common">(2)</a> must exceed <span>$H$</span> because the common progression starts at <span>$c\ge0$</span>. Then <span>$e-jL&gt;H-KL\ge\max(U,V)$</span> and <span>$jL&lt;e+KL-H\le d/2$</span>. Apply <a href="#eq-witness">(4)</a> with <span>$t=jL$</span>. The resulting points lie in <span>$C_{\mathrm{out}}$</span> and are distinct for distinct missing points. This proves the unit-step case, including <span>$a=b=1$</span>.</p>

<h3 id="nonunit-steps-and-small-displacement">3.3. Nonunit steps and small displacement</h3>

<p>Assume <span>$a,b&gt;1$</span> and <span>$0&lt;d&lt;a+b$</span>. Coprimality gives <span>$a+b&lt;L$</span>. Here <span>$c+L,w+L&gt;L-a-b$</span>. Every interior point of <a href="#eq-common">(2)</a> is at least <span>$c+L$</span>, and its reflection in <span>$H/2$</span> is at least <span>$w+L$</span>. By <a href="#eq-membership">(3)</a> only the two endpoints can be missing. The lower one is missing exactly when <span>$c\notin\Gamma$</span>, since its reflection is <span>$w+2KL&gt;L-a-b$</span>. The upper one is missing exactly when <span>$w\notin\Gamma$</span>, since it is <span>$c+2KL&gt;L-a-b$</span>.</p>

<p>Suppose both endpoints are missing. For <span>$s=c,w$</span>, the point <span>$s$</span> is outside <span>$\Gamma$</span> and <span>$s+L$</span> is in <span>$\Gamma$</span>. The first representable point in the class must be exactly <span>$s+L$</span>, giving</p>

<div id="eq-twogaps">$$\mu(c)=c+L,\qquad \mu(w)=w+L.\tag{5}$$</div>

<p>Write their canonical pairs as <span>$(i,j)$</span> and <span>$(p,q)$</span>. Let <span>$i_0$</span> be the remainder of <span>$N$</span> modulo <span>$b$</span>, and <span>$j_0$</span> the remainder of <span>$M$</span> modulo <span>$a$</span>. Since <span>$c+w=U_*+V_*$</span>, reduction modulo <span>$b$</span> and <span>$a$</span> gives</p>

<div>$$i+p=i_0+b\varepsilon,\qquad j+q=j_0+a\eta,
\qquad \varepsilon,\eta\in\{0,1\}.$$</div>

<p>Write <span>$U_*=ai_0+uL$</span> and <span>$V_*=bj_0+vL$</span> with <span>$u,v\ge0$</span> integers. Adding <a href="#eq-twogaps">(5)</a> gives <span>$\varepsilon+\eta=2+u+v$</span>. Thus both carries are one, <span>$u=v=0$</span>, and <span>$U_*,V_*&lt;L$</span>. Since <span>$h=(U_*-V_*+d)/2$</span>, both <span>$\lvert h\rvert $</span> and <span>$\lvert h-d\rvert $</span> are strictly less than <span>$L$</span>.</p>

<p>Define the crossed values</p>

<div>$$z=ai+bq-L,\qquad z'=ap+bj-L .$$</div>

<p>They are below their canonical minima and hence outside <span>$\Gamma$</span>. They satisfy <span>$z,z'\ge -L$</span> and <span>$z+z'=H-2KL$</span>. The pure-sum intersection <span>$P\cap Q$</span> is the set of integers in <span>$[\,\lvert h\rvert ,H-\lvert h-d\rvert \,]$</span> satisfying <span>$x\equiv-h\pmod a$</span> and <span>$x\equiv h\pmod b$</span>. This is obtained by intersecting the hulls <span>$[-h,2U-h]$</span> and <span>$[h,2V+h]$</span> and imposing their respective step congruences. Using the carry identities, <span>$c=h+V_*$</span> and <span>$w=h-d+V_*$</span> give</p>

<div>$$\begin{aligned}z+h&amp;=a(2i-b), &amp; z-h&amp;=b(2q-a),\\
z'+(h-d)&amp;=a(2p-b), &amp; z'-(h-d)&amp;=b(2j-a).\end{aligned}$$</div>

<p>If <span>$i\ge b/2$</span> and <span>$q\ge a/2$</span>, the first line places <span>$z$</span> in the required congruence classes and gives <span>$z\ge\lvert h\rvert $</span>. Also <span>$H-z=2KL+z'\ge L&gt;\lvert h-d\rvert $</span>. Thus <span>$z\in E_0$</span>. If <span>$p\ge b/2$</span> and <span>$j\ge a/2$</span>, the second line gives <span>$z'\ge\lvert h-d\rvert $</span> and the congruences of <span>$H-(P\cap Q)$</span>, since <span>$H+h-d\equiv-h\pmod a$</span> and <span>$H-h+d\equiv h\pmod b$</span>. Also <span>$H-z'=2KL+z\ge L&gt;\lvert h\rvert $</span>. Thus <span>$H-z'\in P\cap Q$</span>, and <span>$H-z'\notin S$</span> by symmetry and <span>$z'\notin\Gamma$</span>.</p>

<p>At least one of these crossings meets its two thresholds. Indeed, <span>$i+p\ge b$</span> and <span>$j+q\ge a$</span>, so at least one index of each coordinate is at or above half its modulus. If neither crossing qualifies, the indices at or above the thresholds must be in the same original pair, and the other pair is strictly below both thresholds. The differences of the two coordinates then have the same sign and nonzero integer magnitudes. This gives <span>$\lvert c-w\rvert =\lvert a(i-p)+b(j-q)\rvert \ge a+b$</span>, contrary to <span>$c-w=d&lt;a+b$</span>. There is therefore a point of <span>$E_0$</span> whenever both endpoints are missing. The top point of <span>$C_{\mathrm{out}}$</span> pays the other loss.</p>

<h3 id="nonunit-steps-and-large-displacement">3.4. Nonunit steps and large displacement</h3>

<p>Assume <span>$a,b&gt;1$</span> and <span>$d\ge a+b$</span>. Call a point of <span>$D$</span> a lower or upper loss according as it lies below or above the part of <span>$S$</span> in its residue class modulo <span>$L$</span>. This part is nonempty. By <a href="#eq-membership">(3)</a>, the tests for the two types are <span>$x\notin\Gamma$</span> and <span>$H-x\notin\Gamma$</span>, respectively. There is at most one lower loss, at <span>$c$</span>, since <span>$c\ge0$</span> and <span>$c+L&gt;L-a-b$</span>.</p>

<p>Index the upper losses by <span>$j\in[0,2K]_{\mathbb{Z}}$</span>, so <span>$x=e+KL-jL$</span>. For <span>$jL&lt;d$</span>, take <span>$t=jL$</span> in <a href="#eq-witness">(4)</a>. If the resulting point were in <span>$R$</span>, then <span>$e-t\in a[-N,N]_{\mathbb{Z}}$</span>. The largest <span>$y\in a[0,N]_{\mathbb{Z}}$</span> congruent to <span>$e-t$</span> modulo <span>$L$</span> exists because <span>$N\ge b$</span>. It satisfies <span>$y\ge e-t$</span>, since for <span>$e-t\ge0$</span> that value is eligible, and otherwise <span>$y\ge0$</span>. Then <span>$y+KL\in S$</span>, lies in the class of <span>$x$</span>, and is at least <span>$x$</span>. This contradicts an upper loss. The same argument excludes <span>$Q$</span> by interchanging the two summands of <span>$S$</span>. The assignments for distinct indices are distinct.</p>

<p>If there is a lower loss, neither step divides <span>$e$</span>, since otherwise <span>$c\ge0$</span> is divisible by that step and belongs to <span>$\Gamma$</span>. Take <span>$t=a$</span> or <span>$t=b$</span> in <a href="#eq-witness">(4)</a>. Both belong to <span>$S$</span> and are strictly less than <span>$d$</span>. The candidate for <span>$t=a$</span> avoids <span>$R$</span>, and can meet <span>$Q$</span> only if <span>$e\equiv a\pmod b$</span>. The candidate for <span>$t=b$</span> avoids <span>$Q$</span>, and can meet <span>$R$</span> only if <span>$e\equiv b\pmod a$</span>. If both are blocked, then <span>$c\equiv e\equiv a+b\pmod L$</span>. As <span>$0&lt;a+b&lt;L$</span> and <span>$c\ge0$</span>, this would give <span>$c\in\Gamma$</span>. Hence one of the two candidates is available, distinct from all assignments with <span>$t=jL$</span>.</p>

<p>It remains to treat configurations having an upper loss with <span>$jL\ge d$</span>. For any such loss,</p>

<div>$$\frac{jL}{2}\ \le\ w+jL=H-x\ \le\ L-a-b .$$</div>

<p>The first inequality uses <span>$w\ge-d/2$</span> and the second uses <span>$H-x\notin\Gamma$</span>. Thus <span>$j=1$</span> and <span>$d\le L$</span>. Also <span>$L-d/2\le w+L\le L-a-b$</span>, so <span>$d\ge 2(a+b)$</span>. In this configuration every index <span>$j\ge2$</span> satisfies <span>$jL\ge d$</span> and cannot be an upper loss. There are therefore at most two upper losses, and at most one lower loss.</p>

<p>In this exceptional configuration neither step divides <span>$e$</span>. Indeed, put <span>$f=w+L=H-e-KL+L$</span>, which is outside <span>$\Gamma$</span>. If <span>$a\mid e$</span>, let <span>$j_0$</span> be the remainder of <span>$M$</span> modulo <span>$a$</span>. Then <span>$f\equiv bj_0\pmod a$</span>, <span>$bj_0&lt;L$</span>, and <span>$V_*\ge bj_0$</span>. Since <span>$d\le L$</span>,</p>

<div>$$f=\frac{U_*+V_*+2L-d}{2}\ge\frac{bj_0+L}{2}&gt;bj_0.$$</div>

<p>This expresses <span>$f$</span> as <span>$bj_0$</span> plus a nonnegative multiple of <span>$a$</span>, contrary to <span>$f\notin\Gamma$</span>. Interchanging <span>$a$</span> and <span>$b$</span> excludes <span>$b\mid e$</span> by the same argument.</p>

<p>Choose one <span>$t$</span> from <span>$\{a,2a\}$</span> and one from <span>$\{b,2b\}$</span>. For the first pair both candidates avoid <span>$R$</span>, and at most one meets <span>$Q$</span>, since <span>$a,2a$</span> have distinct residues modulo <span>$b$</span>. For the second pair both avoid <span>$Q$</span> and at most one meets <span>$R$</span>. The pairs are disjoint by coprimality and <span>$a,b&gt;1$</span>. All four values belong to <span>$S$</span> and lie strictly between <span>$0$</span> and <span>$d$</span>, since <span>$N\ge b\ge2$</span>, <span>$M\ge a\ge2$</span>, and <span>$d\ge2(a+b)$</span>. The two selected points and the top point from <span>$t=0$</span> are distinct members of <span>$C_{\mathrm{out}}$</span> and cover all losses in this configuration.</p>

<p>This finishes the proof of Proposition&nbsp;<a href="#prop-comp">3</a> in all cases.</p>

<h2 id="the-integer-theorem">4. The integer theorem</h2>

<p>Now let <span>$a,b$</span> be arbitrary positive integers and <span>$h\in\mathbb{Z}$</span>. Put <span>$g=\gcd(a,b)$</span> and let <span>$r$</span> be the order of <span>$h$</span> modulo <span>$g$</span>. If <span>$r=1$</span>, scaling by <span>$1/g$</span> gives coprime steps and an integer offset. Proposition&nbsp;<a href="#prop-comp">3</a>, after reflection when required, applies.</p>

<p>If <span>$r\ge3$</span>, the pure and mixed sum components occupy three distinct classes <span>$0,h,2h$</span> modulo <span>$g$</span>. The mixed differences occupy distinct classes <span>$h,-h$</span>, both different from the zero class of the pure differences. Each pure sum and its corresponding pure difference have the same size. The mixed sum and each mixed difference have size <span>$\lvert S\rvert $</span> by index reversal. Hence</p>

<div>$$\lvert A-A\rvert -\lvert A+A\rvert =\lvert S\rvert -\lvert (X-X)\cap(Y-Y)\rvert \ge0.$$</div>

<p>Here <span>$0,a,\ldots,aN,aN+b,\ldots,aN+bM$</span> gives <span>$N+M+1$</span> distinct points of <span>$S$</span>, and the intersection has at most <span>$2\min(N,M)+1$</span> points.</p>

<p>If <span>$r=2$</span>, then <span>$g$</span> is even and <span>$h/(g/2)$</span> is odd. Division by <span>$g/2$</span> leaves two even steps. We use the following parity argument, included to cover this case without additional hypotheses.</p>

<p><strong id="lem-parity">Lemma 4.</strong> If <span>$u,v$</span> are positive integers, <span>$t$</span> is odd, and <span>$N,M\ge0$</span> are integers, the union <span>$2u[0,N]_{\mathbb{Z}}\cup(t+2v[0,M]_{\mathbb{Z}})$</span> is not sum-dominant.</p>

<p><em>Proof.</em> Write <span>$B=u[0,N]_{\mathbb{Z}}+v[0,M]_{\mathbb{Z}}$</span>, <span>$H_0=uN+vM$</span>, and <span>$\delta=t+vM-uN$</span>. Divide the even pure sums and differences by two. The intersections of their respective pure components have sizes</p>

<div>$$I_+=\lvert u[-N,N]_{\mathbb{Z}}\cap(\delta+v[-M,M]_{\mathbb{Z}})\rvert ,
\qquad
I_-=\lvert u[-N,N]_{\mathbb{Z}}\cap v[-M,M]_{\mathbb{Z}}\rvert  .$$</div>

<p>For <span>$I_+$</span> the displayed form comes from translating the scaled pure sums by <span>$-uN$</span>. The odd mixed sums have size <span>$\lvert B\rvert $</span>. Reversing one index in each mixed difference set gives <span>$-t-2vM+2B$</span> and <span>$t-2uN+2B$</span>. Their shifts differ by <span>$2\delta$</span>, so the defect is <span>$I_+-I_-+\lvert (B+\delta)\setminus B\rvert $</span>.</p>

<p>If <span>$q=\gcd(u,v)$</span> does not divide <span>$t$</span>, then <span>$I_+=0$</span> and <span>$B,B+\delta$</span> are in distinct classes modulo <span>$q$</span>. The increasing path used above gives <span>$\lvert B\rvert \ge I_-$</span>. If <span>$q\mid t$</span>, division by <span>$q$</span> preserves oddness of the offset and reduces to <span>$\gcd(u,v)=1$</span>. In that normalization let <span>$s=\lvert \delta\rvert $</span>, <span>$L_0=uv$</span>, and <span>$K_0=\min(\lfloor N/v\rfloor,\lfloor M/u\rfloor)$</span>. For <span>$s=0$</span> the two intersection counts coincide. For <span>$s&gt;H_0$</span> the translated mixed sets are disjoint and <span>$\lvert B\rvert \ge I_-$</span>. For <span>$K_0=0$</span> and <span>$s&gt;0$</span>, <span>$I_-=1$</span>, and translation of a finite nonempty set by a nonzero amount gives at least one new point.</p>

<p>Assume <span>$K_0\ge1$</span> and <span>$1\le s\le H_0$</span>. Then <span>$I_-=2K_0+1$</span>. For <span>$I_+$</span> there is one CRT class modulo <span>$L_0$</span>. The two pure hulls contain intervals of radius <span>$K_0L_0$</span> centered at 0 and <span>$\delta$</span>. If <span>$s\le2K_0L_0$</span>, their intersection has span <span>$2K_0L_0-s$</span>, so it contains at least <span>$2K_0-\lceil s/L_0\rceil$</span> points in that class. The same lower bound is automatic when <span>$s&gt;2K_0L_0$</span>. It follows that</p>

<div id="eq-paritybound">$$I_--I_+\le \lceil s/L_0\rceil+1.\tag{6}$$</div>

<p>For <span>$u,v&gt;1$</span>, the set <span>$B$</span> contains <span>$0,u,v$</span> and omits 1. It cannot be a single chain of step <span>$s$</span>, since that would force <span>$s$</span> to divide <span>$u,v$</span>, hence <span>$s=1$</span>, with 1 in the chain. Each maximal chain of step <span>$s$</span> contributes a distinct new endpoint under a shift by <span>$s$</span>. This gives at least two new points, proving the inequality for <span>$s\le L_0$</span>. The number of new points is the same for either shift sign, since the intersection with the translate has the same size. For <span>$s&gt;L_0$</span>, there are exactly <span>$(u-1)(v-1)$</span> holes in <span>$[0,H_0]_{\mathbb{Z}}\setminus B$</span>. Indeed the <span>$v$</span>-index has the form <span>$r+uj$</span> for <span>$0\le r&lt;u$</span>, <span>$0\le j\le\lfloor(M-r)/u\rfloor$</span>. The corresponding class has <span>$N+1+v\lfloor(M-r)/u\rfloor$</span> points because the intervals <span>$vj+[0,N]_{\mathbb{Z}}$</span> overlap or touch. Summing gives <span>$u(N+1)+v(M+1-u)=H_0+1-(u-1)(v-1)$</span>. In the <span>$s$</span>-point strip above <span>$H_0$</span>, the number of new points is at least <span>$s-(u-1)(v-1)$</span>, by counting the strip's preimages. Writing <span>$s=L_0+k$</span> with <span>$k\ge1$</span> gives <span>$k+u+v-1\ge \lceil s/L_0\rceil+1$</span>, as needed.</p>

<p>If exactly one of <span>$u,v$</span> is one, relabel and translate the union to take <span>$u=1$</span> without changing <span>$s$</span>. Then <span>$B=[0,H_0]_{\mathbb{Z}}$</span> and the boundary has size <span>$s$</span>. For <span>$s\ge2$</span>, <span>$\lceil s/v\rceil+1\le s$</span>. For <span>$s=1$</span>, translate the unit-step interval in the intersection defining <span>$I_+$</span> by <span>$-\delta$</span> relative to the one defining <span>$I_-$</span>. This removes at most one point of the interval, giving <span>$I_--I_+\le1$</span>. If both steps are one, the same interval argument gives <span>$I_--I_+\le s$</span> for every <span>$s\le H_0$</span>. <span aria-label="End of proof">□</span></p>

<p>These three cases exhaust the possible orders of <span>$h$</span> modulo <span>$g$</span>.</p>

<h2 id="real-progressions">5. Real progressions</h2>

<p>Nathanson's finite modeling theorem preserves both sum and difference counts <a href="#ref-nathanson2018">[4, Theorem&nbsp;5]</a>. We give a direct model here that also makes the progression parameters integral with positive steps. With the normalized real parameters <span>$a,b,h$</span> from Section&nbsp;2, let <span>$W=\operatorname{span}_{\mathbb{Q}}\{a,b,h\}$</span>, and choose a rational basis of <span>$W$</span>. The inclusion <span>$W\hookrightarrow\mathbb{R}$</span> corresponds to a real linear functional on the coordinate vectors. The conditions that the functional take positive values on <span>$a,b$</span>, and distinct values on each pair of distinct elements of <span>$A+A$</span> and of <span>$A-A$</span>, hold on an open neighborhood of this functional. There are finitely many conditions. Choose a functional with rational coordinates in the neighborhood. Clearing denominators gives integer values on <span>$a,b,h$</span>, with positive steps. Equal sums and differences remain equal by linearity, and the chosen inequalities prevent new coincidences within either operation set. The image of <span>$A$</span> is therefore a union of two finite integer progressions with exactly the same sum and difference counts. The integer theorem proves Theorem&nbsp;<a href="#thm-main">1</a>.</p>

<h2 id="references">References</h2>

<ol>
<li id="ref-chu2019">Hùng Việt Chu. When sets are not sum-dominant. <em>Journal of Integer Sequences</em>, 22, 2019. Article 19.3.7.</li>
<li id="ref-chu2020">Hùng Việt Chu. The union of two arithmetic progressions with the same common difference is not sum-dominant. <em>Integers</em>, 20, 2020. Paper A87, 11 pp.</li>
<li id="ref-kmp2026">Manish Kumar, Mohan, and Ram Krishna Pandey. The union of two arithmetic progressions with different common differences is not an MSTD set. <em>Integers</em>, 26, 2026. Paper A58, 24 pp.</li>
<li id="ref-nathanson2018">Melvyn B. Nathanson. MSTD sets and Freiman isomorphisms. <em>Functiones et Approximatio Commentarii Mathematici</em>, 58(2):187–205, 2018.</li>
</ol>

{{< citation >}}
