# Limites et continuité

## Définition intuitive et rigoureuse de la limite
La limite d'une fonction $f(x)$ quand $x$ tend vers $a$ décrit le comportement de $f(x)$ dans un voisinage épointé de $a$ ($0 < |x-a| < \delta$), indépendamment de la valeur $f(a)$. Rigoureusement, $\lim_{x \to a} f(x) = L$ signifie : $\forall \varepsilon > 0, \exists \delta > 0$ tel que $0 < |x-a| < \delta \Rightarrow |f(x)-L| < \varepsilon$. La limite bilatérale existe et vaut $L$ si et seulement si les limites latérales sont égales : $\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = L$. Exemple : pour $f(x)=\frac{x^2-1}{x-1}$, $f(1)$ n'existe pas, mais $\lim_{x \to 1} f(x) = 2$.
Mots-clés / Alias : limite bilatérale, epsilon-delta, limites latérales, voisinage épointé, limit definition, one-sided limits

## Lois algébriques des limites et théorème du sandwich
Si $\lim_{x \to a} f(x) = L$ et $\lim_{x \to a} g(x) = M$ sont finies, alors $\lim (cf) = cL$, $\lim (f \pm g) = L \pm M$, $\lim (fg) = LM$, $\lim (f/g) = L/M$ (si $M \neq 0$) et $\lim \sqrt[n]{f} = \sqrt[n]{L}$ (avec $L \ge 0$ si $n$ est pair). Lorsque $f$ oscille, le théorème du sandwich (des gendarmes) s'applique : si $g(x) \le f(x) \le h(x)$ près de $a$ ($x \neq a$) et $\lim_{x \to a} g(x) = \lim_{x \to a} h(x) = L$, alors $\lim_{x \to a} f(x) = L$. Exemple : $-x^2 \le x^2\sin(1/x) \le x^2$ donne $\lim_{x \to 0} x^2\sin(1/x) = 0$.
Mots-clés / Alias : lois des limites, théorème des gendarmes, théorème du sandwich, squeeze theorem, limit laws, opérations limites

## Limites infinies et asymptotes verticales
Une limite infinie survient lorsque $f(x)$ croît ou décroît sans borne près de $a$, typiquement sous la forme $k/0^\pm$ avec $k \neq 0$. La droite $x = a$ est une asymptote verticale (AV) de $f$ si au moins une limite latérale en $a$ vaut $+\infty$ ou $-\infty$. Attention à ne pas confondre une AV avec un trou (discontinuité amovible) : la forme $0/0$ indique souvent un facteur commun annulable qui donne une limite finie, et non une AV. Exemple : $f(x)=\frac{x-2}{x^2-4}=\frac{1}{x+2}$ ($x \neq 2$) possède un trou en $x=2$ ($\lim = 1/4$) mais une AV en $x=-2$ ($\lim_{x \to -2^+} = +\infty$).
Mots-clés / Alias : asymptote verticale, limite infinie, forme k/0, trou vs asymptote, vertical asymptote, infinite limits

## Limites à l'infini et asymptotes horizontales ou obliques
Les limites en $\pm\infty$ décrivent le comportement asymptotique d'une fonction. La droite $y = L$ est une asymptote horizontale (AH) si $\lim_{x \to +\infty} f(x) = L$ ou $\lim_{x \to -\infty} f(x) = L$. Avec un radical, utiliser $\sqrt{x^2} = |x|$ ($x$ si $x > 0$, $-x$ si $x < 0$) lors de la mise en évidence. Une asymptote oblique (AO) $y = ax + b$ ($a \neq 0$) existe si $\lim_{x \to \pm\infty} [f(x)-(ax+b)] = 0$, obtenue par division polynomiale ou via $a = \lim \frac{f(x)}{x}$ et $b = \lim [f(x)-ax]$. Exemple : $\frac{x^2+1}{x-1} = x+1+\frac{2}{x-1}$ a pour AO $y = x+1$.
Mots-clés / Alias : asymptote horizontale, asymptote oblique, limite à l'infini, racine x^2 = |x|, horizontal asymptote, slant asymptote

## Lever les formes indéterminées algébriques 0/0 et infini - infini
Les formes indéterminées $0/0$ et $\infty - \infty$ ne permettent pas de conclure directement et exigent une réécriture algébrique valide pour $x \neq a$ avant d'évaluer la limite. Trois techniques dominent : la factorisation (polynômes, différences de carrés ou de cubes) pour simplifier le facteur $(x-a)$, la multiplication par le conjugué $\sqrt{A} \pm \sqrt{B}$ pour rationaliser, et la mise au dénominateur commun pour les fractions complexes ou $\infty - \infty$. Exemple : $\lim_{x \to 4} \frac{\sqrt{x}-2}{x-4} = \lim_{x \to 4} \frac{x-4}{(x-4)(\sqrt{x}+2)} = \frac{1}{4}$ (valide pour $x \neq 4$).
Mots-clés / Alias : forme indéterminée 0/0, infini moins infini, conjugué, factorisation, dénominateur commun, indeterminate forms

## Continuité en un point, sur un intervalle et théorème des valeurs intermédiaires
Une fonction $f$ est continue en $a$ si $f(a)$ existe, $\lim_{x \to a} f(x)$ existe et $\lim_{x \to a} f(x) = f(a)$; sinon, la discontinuité est amovible (trou), de saut ou infinie. Sur $[a,b]$, $f$ est continue si $f$ est continue sur $]a,b[$, à droite en $a$ et à gauche en $b$. Selon le théorème des valeurs intermédiaires (TVI), si $f$ est continue sur $[a,b]$ et $k$ est entre $f(a)$ et $f(b)$, il existe $c \in ]a,b[$ tel que $f(c)=k$. Par Bolzano, si $f(a)f(b) < 0$, $f$ a un zéro dans $]a,b[$. Exemple : $f(x)=x^3+x-1$ a une racine dans $]0,1[$ car $f(0)=-1$ et $f(1)=1$.
Mots-clés / Alias : continuité, discontinuité amovible, saut, théorème des valeurs intermédiaires, TVI, Bolzano, IVT
