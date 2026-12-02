# Řešení papírových příkladů — Cvičení 12

Všechny číselné výsledky jsou ověřené doplněnými funkcemi ze `src/`
(skript na konci `priklady_12.md`).

---

## Příklad 1 — Hranice, pásmo a vzdálenost bodů

$\mathbf{w} = (3, 4)$, $b = -5$, $g(\mathbf{x}) = 3x_1 + 4x_2 - 5$.

**a)** $\lVert\mathbf{w}\rVert = \sqrt{9 + 16} = 5$, šířka pásma
$2/\lVert\mathbf{w}\rVert = 2/5 = 0{,}4$.

**b)** $z = g(\mathbf{x})/5$:

| bod | $g(\mathbf{x})$ | $z$ | třída |
|:---:|:---:|:---:|:---:|
| $A=(1,1)$ | $3+4-5 = 2$ | $0{,}4$ | $+1$ |
| $B=(1;\ 0{,}5)$ | $3+2-5 = 0$ | $0$ | na hranici ($h\ge0 \Rightarrow +1$) |
| $C=(2,0)$ | $6-5 = 1$ | $0{,}2$ | $+1$ |
| $D=(0,1)$ | $4-5 = -1$ | $-0{,}2$ | $-1$ |
| $E=(0,0)$ | $-5$ | $-1$ | $-1$ |
| $F=(2,1)$ | $6+4-5 = 5$ | $1$ | $+1$ |

**c)** Přesně na hranici ($g = 0$) leží $B$. Přesně na okrajích pásma
($g = \pm 1$, $|z| = 0{,}2$) leží $C$ (kladný okraj) a $D$ (záporný okraj).
Support vektory v hard-margin SVM jsou body na okrajích, tedy $C$ a $D$.
Body $A$, $E$, $F$ leží mimo pásmo ($|g| > 1$), mají $\lambda = 0$ a support
vektory být nemohou. Bod $B$ leží uvnitř pásma ($|g| < 1$). V hard-margin SVM
by taková situace nastat nesměla. V soft-margin SVM by $B$ byl support vektor
s $\lambda = C$.

**d)** S $2\mathbf{w} = (6, 8)$ a $2b = -10$:
- **Hranice se nezmění:** $6x_1 + 8x_2 - 10 = 0 \iff 3x_1 + 4x_2 - 5 = 0$.
- **Vzdálenosti $z$ se nezmění:** $z = 2g/(2\lVert\mathbf{w}\rVert) = g/\lVert\mathbf{w}\rVert$.
- **Hodnoty $g$ se zdvojnásobí** (např. $g(A) = 4$, $g(C) = 2$).

Stejná hranice má tedy nekonečně mnoho zápisů $(k\mathbf{w}, kb)$ pro $k > 0$.
Podmínka $g(\mathbf{x}') = \pm 1$ pro nejbližší body vybírá z nich jeden
(normalizuje měřítko). Teprve díky ní platí, že vzdálenost nejbližšího bodu od
hranice je $1/\lVert\mathbf{w}\rVert$ a šířka pásma $2/\lVert\mathbf{w}\rVert$.
Maximalizace pásma se tak stává minimalizací $\lVert\mathbf{w}\rVert^2$ za podmínek
$y_i g(\mathbf{x}_i) \ge 1$. Bez normalizace by „maximalizovat $g$“ nemělo smysl,
protože $g$ lze libovolně zvětšit vynásobením konstantou.

---

## Příklad 2 — Gramovy matice tří bodů

$\mathbf{x}_1 = (1,0)$, $\mathbf{x}_2 = (0,1)$, $\mathbf{x}_3 = (1,1)$.

**a)** Lineární jádro, $K_{ij} = \mathbf{x}_i^\top\mathbf{x}_j$:
$$K = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 1 & 1 & 2 \end{pmatrix}$$

**b)** Polynomiální jádro, $r = 2$ (každý prvek $K$ umocněný **po prvcích**):
$$K_{\text{poly}} = \begin{pmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 1 & 1 & 4 \end{pmatrix}$$
Maticový součin by dal něco jiného:
$$K\cdot K = \begin{pmatrix} 2 & 1 & 3 \\ 1 & 2 & 3 \\ 3 & 3 & 6 \end{pmatrix}$$
Prvek $(K\cdot K)_{ij} = \sum_k K_{ik}K_{kj}$ míchá podobnosti s ostatními body.
Není to tedy $(\mathbf{x}_i^\top\mathbf{x}_j)^2$. Navíc pro nečtvercovou
`gram(x, z)` by maticová mocnina ani neexistovala.

**c)** Čtverce vzdáleností: $\lVert\mathbf{x}_1-\mathbf{x}_2\rVert^2 = 2$,
$\lVert\mathbf{x}_1-\mathbf{x}_3\rVert^2 = 1$, $\lVert\mathbf{x}_2-\mathbf{x}_3\rVert^2 = 1$:
$$D = \begin{pmatrix} 0 & 2 & 1 \\ 2 & 0 & 1 \\ 1 & 1 & 0 \end{pmatrix},\qquad
K_{\text{RBF}} = 2^{-D} = \begin{pmatrix} 1 & 0{,}25 & 0{,}5 \\ 0{,}25 & 1 & 0{,}5 \\ 0{,}5 & 0{,}5 & 1 \end{pmatrix}$$

**d)** Matice je symetrická, protože $\lVert\mathbf{a}-\mathbf{b}\rVert = \lVert\mathbf{b}-\mathbf{a}\rVert$.
Na diagonále jsou jedničky: vzdálenost bodu od sebe je 0 a $e^{0} = 1$, takže
každý bod je sám sobě maximálně podobný. Nejméně podobné jsou $\mathbf{x}_1$
a $\mathbf{x}_2$ ($0{,}25$), protože jsou od sebe nejdál ($d^2 = 2$).

**e)**
- $\gamma\to\infty$: mimodiagonální prvky $e^{-\gamma d^2}\to 0$, takže $K\to I$
  (jednotková matice). Každý bod je podobný jen sám sobě. SVM si
  trénovací body „zapamatuje“: téměř všechny budou support vektory, hranice
  obtáčí jednotlivé body a model se přeučí. Daleko od dat vrací $h\approx b$.
- $\gamma\to 0$: všechny prvky $\to 1$, takže $K\to\mathbf{1}\mathbf{1}^\top$.
  Všechny body vypadají stejně a SVM je nedokáže rozlišit. $h(\mathbf{x})$
  je skoro konstanta a model je nedoučený.

**f)**
$$K_{\text{eff}} = K + 1 = \begin{pmatrix} 2 & 1 & 2 \\ 1 & 2 & 2 \\ 2 & 2 & 3 \end{pmatrix}$$

---

## Příklad 3 — Kernelový trik na konkrétních vektorech

$\varphi(\mathbf{x}) = (x_1^2,\ \sqrt2\,x_1x_2,\ x_2^2)$.

**a)** $\mathbf{a} = (1,2)$, $\mathbf{b} = (3,-1)$: $\mathbf{a}^\top\mathbf{b} = 3 - 2 = 1$,
takže $K = 1^2 = 1$.

**b)** $\varphi(\mathbf{a}) = (1,\ 2\sqrt2,\ 4)$, $\varphi(\mathbf{b}) = (9,\ -3\sqrt2,\ 1)$,
$$\varphi(\mathbf{a})^\top\varphi(\mathbf{b}) = 9 - 2\sqrt2\cdot3\sqrt2 + 4 = 9 - 12 + 4 = 1.$$
Výsledek se shoduje s a).

**c)** $\mathbf{a} = (2,1)$, $\mathbf{b} = (1,3)$: $\mathbf{a}^\top\mathbf{b} = 2 + 3 = 5$,
takže $K = 25$.
$\varphi(\mathbf{a}) = (4,\ 2\sqrt2,\ 1)$, $\varphi(\mathbf{b}) = (1,\ 3\sqrt2,\ 9)$,
skalární součin je $4 + 12 + 9 = 25$. Opět shoda.

**d)**
- Jádro přímo: skalární součin ve 2D potřebuje 2 násobení, umocnění 1,
  celkem **3 násobení** (a 1 sčítání).
- Přes $\varphi$: každý obraz stojí 4 násobení ($x_1^2$, $x_1x_2$, krát $\sqrt2$,
  $x_2^2$), oba tedy 8. Skalární součin ve 3D přidá 3. Celkem **11 násobení**
  (a 2 sčítání).

Kernelový trik je levnější už ve 2D. S rostoucí dimenzí a stupněm se rozdíl
dramaticky zvětšuje.

**e)** Pro $d = 3$, $r = 2$:
$$(a_1b_1 + a_2b_2 + a_3b_3)^2 = \sum_i a_i^2b_i^2 + 2\sum_{i<j}a_ia_jb_ib_j,$$
takže
$$\varphi(\mathbf{x}) = (x_1^2,\ x_2^2,\ x_3^2,\ \sqrt2\,x_1x_2,\ \sqrt2\,x_1x_3,\ \sqrt2\,x_2x_3).$$
Složek je **6** $= \binom{d+1}{2}$. Obecně má homogenní polynom stupně $r$
v $d$ proměnných $\binom{d+r-1}{r}$ složek. Například pro $d = 30$ a $r = 3$ je
to 4960 složek, kdežto jádro potřebuje jen jeden skalární součin ve 30D.

**f)** $e^{-\gamma\lVert\mathbf{a}-\mathbf{b}\rVert^2} = e^{-\gamma\lVert\mathbf{a}\rVert^2}e^{-\gamma\lVert\mathbf{b}\rVert^2}e^{2\gamma\mathbf{a}^\top\mathbf{b}}$
a Taylorův rozvoj $e^{2\gamma\mathbf{a}^\top\mathbf{b}} = \sum_{k=0}^\infty \frac{(2\gamma)^k}{k!}(\mathbf{a}^\top\mathbf{b})^k$
obsahuje polynomiální jádra **všech** stupňů. Zobrazení $\varphi$ má proto
nekonečně mnoho složek a explicitně ho sestavit nelze. Kernelový trik je
u RBF nutnost, ne zkratka.

---

## Příklad 4 — Duál, gradient a krok projektovaného výstupu

$\mathbf{x}_1 = (1,0)$, $y_1 = +1$, $\mathbf{x}_2 = (-1,0)$, $y_2 = -1$, lineární jádro.

**a)**
$$K = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix},\quad
K_{\text{eff}} = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix},\quad
\mathbf{y}\mathbf{y}^\top = \begin{pmatrix} 1 & -1 \\ -1 & 1 \end{pmatrix},\quad
Q = \begin{pmatrix} 2 & 0 \\ 0 & 2 \end{pmatrix}.$$

**b)**
$$L(\lambda_1,\lambda_2) = \lambda_1 + \lambda_2 - \tfrac12(2\lambda_1^2 + 2\lambda_2^2) = \lambda_1 + \lambda_2 - \lambda_1^2 - \lambda_2^2.$$
- $L(0,0) = 0$.
- $L(0{,}3;\ 0{,}2) = 0{,}5 - 0{,}09 - 0{,}04 = 0{,}37$.

**c)** $\nabla L = \mathbf{1} - Q\boldsymbol\lambda = (1 - 2\lambda_1,\ 1 - 2\lambda_2)$:
- v bodě $(0,0)$ je to $(1,\ 1)$,
- v bodě $(0{,}3;\ 0{,}2)$ je to $(0{,}4;\ 0{,}6)$.

**d)** $\boldsymbol\lambda \leftarrow \operatorname{clip}\big((0,0) + 0{,}1\cdot(1,1),\ 0,\ 1\big) = (0{,}1;\ 0{,}1)$.
$L(0{,}1;\ 0{,}1) = 0{,}2 - 0{,}02 = 0{,}18 > 0$, takže **ano, $L$ vzrostlo**.

**e)** Před projekcí: $(0{,}3;\ 0{,}2) + 0{,}5\cdot(0{,}4;\ 0{,}6) = (0{,}5;\ 0{,}5)$.
Po projekci do $[0;\ 0{,}4]$: $(0{,}4;\ 0{,}4)$. **Projekce je aktivní u obou
složek** (obě by přesáhly $C = 0{,}4$). $L(0{,}4;\ 0{,}4) = 0{,}8 - 0{,}32 = 0{,}48$.

**f)** $\nabla L = 0 \Rightarrow \lambda_1 = \lambda_2 = 0{,}5$. Pro $C \ge 0{,}5$
je bod přípustný a $L_{\max} = 1 - 0{,}5 = 0{,}5$.
- $\mathbf{w} = 0{,}5\cdot(+1)\cdot(1,0) + 0{,}5\cdot(-1)\cdot(-1,0) = (1,\ 0)$,
- $b = 0{,}5 - 0{,}5 = 0$,
- $\lVert\mathbf{w}\rVert = 1$, šířka pásma $= 2$.

**Odpovídá geometrii:** body jsou od sebe vzdálené 2, hranice $x_1 = 0$ leží
přesně uprostřed a oba body leží na okrajích pásma ($g(\mathbf{x}_1) = 1$,
$g(\mathbf{x}_2) = -1$). Protože $b = 0$, nezkresluje tu foldnutí biasu do
jádra výsledek (penalizace $b^2$ je nulová).

**g)** $h(\mathbf{x}) = 0{,}5\,(x_1 + 1) - 0{,}5\,(-x_1 + 1) = x_1$.
- $(0{,}5;\ 3)$: $h = 0{,}5 \ge 0$, třída $+1$ (uvnitř pásma, $|h| < 1$).
- $(-2,\ 1)$: $h = -2 < 0$, třída $-1$ (mimo pásmo).

---

## Příklad 5 — Klasifikace nového bodu RBF jádrem

$\gamma = \ln 2$, tedy $K = 2^{-d^2}$.

**a)** $b = 0{,}5\cdot(+1) + 0{,}25\cdot(-1) + 0{,}25\cdot(-1) = 0$.

**b)** $\mathbf{p} = (1,0)$:

| SV | $d^2$ | $K$ | $\lambda_i y_i K$ |
|:---:|:---:|:---:|:---:|
| $(0,0)$ | 1 | $0{,}5$ | $+0{,}25$ |
| $(2,0)$ | 1 | $0{,}5$ | $-0{,}125$ |
| $(0,2)$ | 5 | $1/32 = 0{,}03125$ | $-0{,}0078125$ |

$h(\mathbf{p}) = 0{,}25 - 0{,}125 - 0{,}0078125 + 0 = 0{,}1171875$, třída **$+1$**.

**c)** $\mathbf{q} = (2,1)$:

| SV | $d^2$ | $K$ | $\lambda_i y_i K$ |
|:---:|:---:|:---:|:---:|
| $(0,0)$ | 5 | $1/32$ | $+0{,}015625$ |
| $(2,0)$ | 1 | $0{,}5$ | $-0{,}125$ |
| $(0,2)$ | 5 | $1/32$ | $-0{,}0078125$ |

$h(\mathbf{q}) = 0{,}015625 - 0{,}125 - 0{,}0078125 = -0{,}1171875$, třída **$-1$**.

**d)** Bod $(0,0)$:

| SV | $d^2$ | $K$ | $\lambda_i y_i K$ |
|:---:|:---:|:---:|:---:|
| $(0,0)$ | 0 | $1$ | $+0{,}5$ |
| $(2,0)$ | 4 | $1/16$ | $-0{,}015625$ |
| $(0,2)$ | 4 | $1/16$ | $-0{,}015625$ |

$h = 0{,}46875$, třída $+1$. Bod je **zařazen správně** ($y = +1$), ale
$|h| < 1$, takže leží **uvnitř pásma**. V soft-margin SVM to odpovídá
support vektoru, který porušuje okraj (typicky $\lambda_i = C$).

**e)** Pro $(10,10)$ jsou všechny čtverce vzdáleností velké
($200$, $164$, $164$), takže $K \approx 2^{-164} \approx 0$ a
$h(\mathbf{x}) \to b = 0$. Predikce je dána jen prahem (zde přesně na
hranici, konvence $h\ge0 \Rightarrow +1$). RBF SVM daleko od trénovacích dat
**nemá žádnou informaci**: všem vzdáleným bodům přiřadí stejnou třídu podle
znaménka $b$. Taková predikce je nespolehlivá (extrapolace).

---

## Příklad 6 — Úvahy o $C$, $\gamma$ a support vektorech

**a)** $\boldsymbol\lambda = (0;\ 0{,}3;\ 1;\ 0;\ 1;\ 0{,}7)$, $C = 1$.
- **Support vektory:** body 2, 3, 5, 6 ($\lambda > 0$).
- **Přesně na okraji pásma** ($0 < \lambda < C$): body 2 a 6.
- **Uvnitř pásma nebo na nesprávné straně** ($\lambda = C$): body 3 a 5.
- Body 1 a 4 ($\lambda = 0$) leží mimo pásmo (nebo na jeho okraji) na správné
  straně.

**b)** Odstranění bodu 4 ($\lambda_4 = 0$) **hranici nezmění**: bod do
$h(\mathbf{x})$ nepřispívá a stávající řešení splňuje podmínky optimality
i bez něj. Odstranění bodu 3 ($\lambda_3 = C$) hranici **obecně změní**,
protože bod je support vektor a jeho člen $\lambda_3 y_3 K(\mathbf{x}_3,\cdot)$
z rozhodovací funkce zmizí.

**c)** Pravděpodobně je příliš velké **$\gamma$**. Při velkém $\gamma$ je
Gramova matice skoro jednotková: každý bod ovlivňuje jen své nejbližší okolí.
Model si proto zapamatuje každý trénovací bod (všech 398 je support vektorem,
trénovací přesnost 1,000), ale negeneralizuje (test 0,63, blízko podílu větší
třídy). Daleko od trénovacích bodů vrací $h \approx b$. Velké $C$ samo o sobě
by spíš počet support vektorů **snižovalo**.

**d)** Box $0 \le \lambda_i \le C$:
- Při malém $C$ jsou všechna $\lambda_i$ shora silně omezená, takže
  $\lVert\mathbf{w}\rVert^2 = \sum_{ij}\lambda_i\lambda_j y_iy_jK_{ij}$ je malé
  a **pásmo $2/\lVert\mathbf{w}\rVert$ je široké**. Do širokého pásma spadne
  mnoho bodů, ty narazí na strop ($\lambda_i = C$) a všechny jsou support vektory.
- Se zvětšováním $C$ se box rozšiřuje, $\lambda_i$ mohou růst, roste
  $\lVert\mathbf{w}\rVert$ a **pásmo se zužuje**. Do užšího pásma padne méně
  bodů, takže **support vektorů ubývá**. Porušení okraje je dražší
  a model víc respektuje trénovací data.

**e)** Krok byl příliš velký. Duál je konkávní kvadratická funkce
s Hessiánem $-Q$. Gradientní výstup ve směru vlastního vektoru $Q$
s vlastním číslem $\mu$ násobí odchylku od optima faktorem $(1 - \eta\mu)$.
Pro $\eta > 2/\mu_{\max}$ je $|1 - \eta\mu_{\max}| > 1$, takže iterace
v tomto směru osciluje s rostoucí amplitudou a $L$ místo růstu klesá
(do záporných hodnot, případně až k $-\infty$, kterou drží jen ořez boxu).
Stabilní je krok $0 < \eta < 2/\mu_{\max}$. Volba `lr: auto` používá
$\eta = 1/\mu_{\max}$, která je vždy stabilní.

**f)** SVM (zvlášť s RBF jádrem) pracuje se **vzdálenostmi a skalárními
součiny**, a ty závisí na měřítku příznaků. Kdyby jeden příznak byl v mm
a ostatní v m, jeho hodnoty by byly zhruba 1000× větší. Ve
$\lVert\mathbf{a}-\mathbf{b}\rVert^2$ by úplně převážil a ostatní příznaky by
RBF jádro prakticky ignorovalo. Žádné jediné $\gamma$ by navíc nesedělo na
všechny příznaky: pro mm by bylo moc velké, pro m moc malé. Standardizace dá
všem příznakům srovnatelnou váhu, umožní rozumně volit jedno $\gamma$
a zlepší podmíněnost matice $Q$ (menší $\mu_{\max}$, větší stabilní krok,
rychlejší konvergence).
