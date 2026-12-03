# Théorèmes d'analyse et règle de L'Hôpital

## Théorème des valeurs extrêmes (Weierstrass) et théorème de Fermat
Le théorème de Weierstrass garantit qu'une fonction $f$ continue sur un intervalle fermé borné $[a,b]$ atteint au moins un maximum absolu et un minimum absolu sur $[a,b]$ (aux bornes ou à l'intérieur). Le théorème de Fermat précise que si $f$ possède un extremum local en un point intérieur $c\in]a,b[$ et est dérivable en $c$, alors $f'(c)=0$. Piège : la réciproque est fausse ($f'(c)=0$ n'implique pas d'extremum).
Exemple : $f(x)=x^3$ vérifie $f'(0)=0$ sans extremum en $0$ ; $g(x)=|x|$ a un minimum en $0$ où $g'(0)$ n'existe pas.
Mots-clés / Alias : Weierstrass, théorème des valeurs extrêmes, extreme value theorem, théorème de Fermat, point critique, extremum absolu, réciproque fausse

## Théorème de Rolle
Le théorème de Rolle s'applique à toute fonction $f$ vérifiant trois hypothèses : 1) $f$ est continue sur $[a,b]$ ; 2) $f$ est dérivable sur $]a,b[$ ; 3) $f(a)=f(b)$. Conclusion : il existe au moins un $c\in]a,b[$ tel que $f'(c)=0$ (tangente horizontale). Combiné au théorème des valeurs intermédiaires (TVI), le théorème de Rolle prouve l'unicité d'une racine par l'absurde : deux racines distinctes forceraient un zéro de $f'$.
Exemple : $f(x)=x^3+3x+1$ s'annule sur $[-1,0]$ (TVI) ; comme $f'(x)=3x^2+3>0$ ne s'annule jamais, cette racine est unique par Rolle.
Mots-clés / Alias : théorème de Rolle, Rolle's theorem, f'(c)=0, tangente horizontale, unicité de racine, TVI, trois hypothèses

## Théorème des accroissements finis (Lagrange)
Si $f$ est continue sur $[a,b]$ et dérivable sur $]a,b[$, le théorème des accroissements finis (TAF) assure l'existence de $c\in]a,b[$ tel que $f'(c)=\frac{f(b)-f(a)}{b-a}$ : la pente tangente égale la pente sécante. Corollaires clés sur un **seul intervalle** $I$ : $f'(x)>0$ implique $f$ strictement croissante, $f'(x)<0$ décroissante, et $f'(x)=0$ sur $I$ implique $f$ constante. Attention : sur une union d'intervalles disjoints, la constante peut différer sur chaque composante.
Exemple : $f(x)=x^2$ sur $[1,3]$ donne $2c=(9-1)/(3-1)=4$, d'où $c=2\in]1,3[$.
Mots-clés / Alias : théorème des accroissements finis, TAF, Lagrange, mean value theorem, MVT, monotonie, fonction constante sur un intervalle

## Théorème des accroissements finis généralisé (Cauchy)
Si $f$ et $g$ sont continues sur $[a,b]$, dérivables sur $]a,b[$, avec $g'(x)\neq 0$ sur $]a,b[$, alors $g(b)\neq g(a)$ et il existe un **même point** $c\in]a,b[$ tel que $\frac{f'(c)}{g'(c)}=\frac{f(b)-f(a)}{g(b)-g(a)}$. Piège : appliquer Lagrange séparément à $f$ et $g$ produit deux points $c_1\neq c_2$ distincts. Le théorème de Cauchy fonde la démonstration de la règle de L'Hôpital et s'interprète géométriquement sur la courbe $(g(t),f(t))$.
Exemple : $f(x)=x^2$, $g(x)=x^3$ sur $[0,1]$ donnent $\frac{2c}{3c^2}=\frac{1}{1}$, d'où $c=2/3\in]0,1[$.
Mots-clés / Alias : théorème de Cauchy, TAF généralisé, Cauchy mean value theorem, même point c, g'(x) non nul, preuve de L'Hôpital

## Règle de L'Hôpital pour les formes 0/0 et infini/infini
Pour une limite $\lim_{x\to a}\frac{f(x)}{g(x)}$ donnant une forme indéterminée $0/0$ ou $\infty/\infty$, si $f,g$ sont dérivables près de $a$ avec $g'(x)\neq 0$ et si $\lim_{x\to a}\frac{f'(x)}{g'(x)}=L$ existe (fini ou $\pm\infty$), alors $\lim_{x\to a}\frac{f(x)}{g(x)}=L$. On dérive numérateur et dénominateur séparément (jamais la règle du quotient) et on revérifie l'indétermination avant chaque réapplication. Si le quotient des dérivées oscille sans limite, la règle ne conclut pas (ex. $\frac{x+\sin x}{x}$ en $+\infty$).
Exemple : $\lim_{x\to 0}\frac{e^x-1}{x}=\lim_{x\to 0}\frac{e^x}{1}=1$ (forme $0/0$).
Mots-clés / Alias : règle de L'Hôpital, L'Hopital's rule, forme 0/0, forme infini sur infini, dérivation séparée, revérifier indétermination, oscillation

## Formes indéterminées indirectes : 0*infini, infini-infini, 0^0, 1^infini, infini^0
Les formes indirectes se ramènent à $0/0$ ou $\infty/\infty$ avant d'appliquer L'Hôpital. Produit $0\cdot\infty$ : écrire $fg=\frac{f}{1/g}$ ou $\frac{g}{1/f}$. Différence $\infty-\infty$ : mettre au dénominateur commun, factoriser ou conjuguer. Puissances $0^0$, $1^\infty$, $\infty^0$ : poser $y=f^g$, calculer $L=\lim g\ln f$, puis revenir à $\lim y=e^L$. Distinguer des formes déterminées : $0^\infty=0$ et $\infty^\infty=\infty$ (aucun recours à L'Hôpital).
Exemple : $\lim_{x\to\infty}(1+1/x)^x$ ($1^\infty$) : $\ln y=\frac{\ln(1+1/x)}{1/x}\to 1$, donc $y\to e^1=e$.
Mots-clés / Alias : formes indéterminées indirectes, 0*infini, infini-infini, 0^0, 1^infini, infini^0, passage au logarithme, formes déterminées
