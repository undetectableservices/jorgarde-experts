# Approximations et méthodes numériques

## Linéarisation et approximation linéaire locale
La linéarisation d'une fonction dérivable $f$ près de $x=a$ remplace la courbe par sa tangente : $L(x)=f(a)+f'(a)(x-a)$. L'approximation $f(x)\approx L(x)$ est précise pour $|x-a|$ petit. La concavité indique le sens de l'erreur : si $f$ est concave vers le bas ($f''<0$) près de $a$, la tangente passe au-dessus et $L(x)$ surestime $f(x)$ ; si $f$ est concave vers le haut ($f''>0$), la tangente passe dessous et $L(x)$ sous-estime $f(x)$. Exemple : $f(x)=\sqrt{x}$ en $a=4$ donne $L(x)=2+\frac{1}{4}(x-4)$, d'où $\sqrt{4{,}2}\approx 2{,}05$ (surestimation car $f''<0$).
Mots-clés / Alias : linearization, approximation linéaire, tangente, $L(x)=f(a)+f'(a)(x-a)$, surestimation, sous-estimation.

## Différentielles dy et propagation d'erreurs
Pour une fonction dérivable $y=f(x)$ et un petit accroissement $dx=\Delta x$, la différentielle $dy=f'(x)\,dx$ approche la variation réelle $\Delta y=f(x+\Delta x)-f(x)$ via $\Delta y\approx dy$. En sciences, les différentielles propagent une incertitude $|dx|$ : erreur absolue $|dy|$, erreur relative $|dy/y|$ et erreur en pourcentage $100\times |dy/y|$. Exemple : une sphère de rayon $r=10\,\text{cm}\pm 0{,}1\,\text{cm}$ et de volume $V=\frac{4}{3}\pi r^3$ a $dV=4\pi r^2 dr$, soit une erreur relative $|dV/V|=3|dr/r|=3\,\%$.
Mots-clés / Alias : differentials, différentielle $dy$, propagation d'erreurs, erreur relative, erreur absolue, $\Delta y \approx dy$.

## Polynômes de Taylor et de Maclaurin
Le polynôme de Taylor d'ordre $n$ en $a$ d'une fonction $f$ $n$ fois dérivable approche $f$ par $T_n(x)=\sum_{k=0}^n \frac{f^{(k)}(a)}{k!}(x-a)^k$, égalisant les $n$ premières dérivées en $a$. Pour $a=0$, c'est le polynôme de Maclaurin. Développements usuels en $0$ : $e^x\approx 1+x+\frac{x^2}{2!}+\cdots+\frac{x^n}{n!}$, $\sin x\approx x-\frac{x^3}{3!}+\frac{x^5}{5!}-\cdots$, $\cos x\approx 1-\frac{x^2}{2!}+\frac{x^4}{4!}-\cdots$, et $\ln(1+x)\approx x-\frac{x^2}{2}+\frac{x^3}{3}-\cdots$ ($-1<x\le 1$). Exemple : $T_3(x)=x-\frac{x^3}{6}$ donne $\sin(0{,}1)\approx 0{,}099833$.
Mots-clés / Alias : Taylor polynomial, Maclaurin, développement limité, polynôme de Taylor, $T_n(x)$, séries usuelles.

## Reste de Lagrange et majoration d'erreur de Taylor
Si $f$ est $(n+1)$ fois dérivable entre $a$ et $x$, l'erreur commise en remplaçant $f(x)$ par $T_n(x)$ vaut le reste de Lagrange : $R_n(x)=f(x)-T_n(x)=\frac{f^{(n+1)}(c)}{(n+1)!}(x-a)^{n+1}$, pour un $c$ entre $a$ et $x$. Comme $c$ est inconnu, une borne $M\ge |f^{(n+1)}(t)|$ pour tout $t$ entre $a$ et $x$ donne la majoration $|R_n(x)|\le \frac{M}{(n+1)!}|x-a|^{n+1}$. Exemple : pour $\sin(0{,}2)$ avec $T_3(x)$, $|f^{(4)}(t)|=|\sin t|\le 1$, donc $|R_3(0{,}2)|\le \frac{1}{24}(0{,}2)^4\approx 6{,}67\times 10^{-5}$.
Mots-clés / Alias : Lagrange remainder, reste de Lagrange, majoration d'erreur, Taylor error bound, $R_n(x)$, borne $M$.

## Méthode numérique de Newton-Raphson
La méthode de Newton-Raphson résout numériquement $f(x)=0$ pour $f$ dérivable en remplaçant la courbe par sa tangente à chaque étape. Depuis une valeur initiale $x_0$, la récurrence $x_{n+1}=x_n-\frac{f(x_n)}{f'(x_n)}$ offre une convergence quadratique près d'une racine simple (les décimales exactes doublent environ par itération). Cas d'échec : tangente horizontale $f'(x_n)=0$ (division par zéro), cycle oscillant entre valeurs, ou mauvais $x_0$ provoquant une divergence. Exemple : pour $x^2-2=0$ et $x_0=1$, $x_1=1{,}5$ puis $x_2=\frac{17}{12}\approx 1{,}4167\approx \sqrt{2}$.
Mots-clés / Alias : Newton's method, Newton-Raphson, racine numérique, convergence quadratique, root finding, $x_{n+1}$.

## Équations différentielles séparables simples et modèles exponentiels
Une équation différentielle séparable $\frac{dy}{dt}=g(t)h(y)$ se résout en séparant les variables ($\frac{dy}{h(y)}=g(t)\,dt$) puis en intégrant. Le modèle exponentiel $\frac{dy}{dt}=ky$ admet la solution $y(t)=y_0 e^{kt}$ ($y_0=y(0)$) pour la croissance ($k>0$) ou la décroissance ($k<0$), avec demi-vie $t_{1/2}=\frac{\ln 2}{|k|}$. La loi de refroidissement de Newton $T'(t)=k(T-T_a)$, où $T_a$ est la température ambiante, donne $T(t)=T_a+(T_0-T_a)e^{kt}$. Exemple : un café à $90\,^\circ\text{C}$ dans une pièce à $20\,^\circ\text{C}$ suit $T(t)=20+70e^{kt}$.
Mots-clés / Alias : separable differential equation, équation séparable, modèle exponentiel, demi-vie, half-life, Newton cooling.
