# Analyse de courbes

## Nombres critiques et méthode de l'intervalle fermé
Un nombre critique d'une fonction réelle $f$ est une valeur $c \in \text{dom}(f)$ où $f'(c)=0$ ou $f'(c)$ n'existe pas. Piège : une asymptote verticale (AV) hors domaine n'est jamais un nombre critique, même si $f'$ y est indéfinie. Pour une fonction continue $f$ sur un intervalle fermé $[a,b]$, la méthode de l'intervalle fermé évalue $f$ aux bornes $a,b$ et aux critiques de $]a,b[$ : la plus grande valeur donne le maximum absolu et la plus petite le minimum absolu. Exemple : $f(x)=x^3-3x$ sur $[-2,2]$ a $f'(x)=3(x^2-1)=0 \implies c=\pm 1$ ; $f(-2)=-2$, $f(-1)=2$, $f(1)=-2$, $f(2)=2$.
Mots-clés / Alias : critical number, extrema absolus, closed interval method, nombre critique, $f'(c)=0$.

## Croissance, décroissance et test de la dérivée première
Sur un intervalle où $f$ est dérivable, le signe de la dérivée première $f'$ fixe la monotonie : $f$ croît si $f'(x)>0$ et décroît si $f'(x)<0$. Le test de la dérivée première classe tout nombre critique $c$ où $f$ est continue : si $f'$ passe de $+$ à $-$ en $c$, $f(c)$ est un maximum relatif ; de $-$ à $+$, un minimum relatif ; sans changement de signe, aucun extremum. Inclure toutes les discontinuités et valeurs interdites dans le tableau de signes de $f'$, car $f'$ peut y changer de signe sans créer d'extremum. Exemple : $f(x)=1/x$ vérifie $f'(x)=-1/x^2<0$ partout sauf en $x=0$ (AV).
Mots-clés / Alias : first derivative test, monotonie, croissance, décroissance, extremum relatif, tableau de signes.

## Concavité, points d'inflexion et test de la dérivée seconde
La dérivée seconde $f''$ décrit la concavité d'une fonction deux fois dérivable $f$ : concave vers le haut ($\cup$) si $f''(x)>0$, vers le bas ($\cap$) si $f''(x)<0$. Un point $(c,f(c))$ est un point d'inflexion (PI) seulement si $f$ est continue en $c$ et si la concavité change de part et d'autre de $c$. Le test de la dérivée seconde classe un point stationnaire $c$ ($f'(c)=0$) : $f''(c)>0$ donne un minimum relatif, $f''(c)<0$ un maximum relatif, et $f''(c)=0$ est non concluant (recourir au test de $f'$). Exemple : $f(x)=x^4$ donne $f''(0)=0$ avec un min en $0$, mais $x^3$ a un PI en $0$.
Mots-clés / Alias : second derivative test, concavité, inflection point, point d'inflexion, $f''(c)=0$, convexe.

## Tableau de variation complet et protocole d'esquisse de courbe
Le protocole d'esquisse du graphe d'une fonction $f$ comporte huit étapes : 1) trouver $\text{dom}(f)$ ; 2) calculer les intersections ($f(0)$ et $f(x)=0$) ; 3) repérer symétries et périodicité ; 4) déterminer les asymptotes (AV, AH, AO) par limites ; 5) étudier $f'$ (zéros et discontinuités) ; 6) étudier $f''$ ; 7) bâtir le tableau de variation unifié alignant $x$, signes de $f'$, signes de $f''$ et flèches courbées de $f$ (extrema, PI, limites) ; 8) esquisser la courbe avec asymptotes et points clés. Exemple : $f(x)=xe^{-x}$ sur $\mathbb{R}$ a une AH $y=0$ en $+\infty$, un max en $x=1$ et un PI en $x=2$.
Mots-clés / Alias : curve sketching, tableau de variation, esquisse de courbe, asymptotes, étude de fonction.

## Classification des points stationnaires et singuliers
Les nombres critiques d'une fonction continue $f$ se répartissent en points stationnaires ($f'(c)=0$, tangente horizontale) et points singuliers ($f'(c)$ inexistante). Un point stationnaire est un maximum relatif ($f'$ : $+$ à $-$), un minimum relatif ($f'$ : $-$ à $+$) ou un PI à tangente horizontale (ex. $x^3$ en $0$). Un point singulier présente trois cas : point anguleux (dérivées latérales finies distinctes, ex. $|x|$ en $0$), rebroussement (dérivées latérales $\pm\infty$ opposées, ex. $x^{2/3}$ en $0$) ou tangente verticale sans extremum (ex. $x^{1/3}$ en $0$).
Mots-clés / Alias : stationary point, point anguleux, cusp, rebroussement, tangente verticale, point singulier.

## Lecture graphique de f à partir de f' et f''
Le graphe de la dérivée $f'$ d'une fonction continue $f$ suffit à esquisser $f$ : $f$ croît où $f'>0$ et décroît où $f'<0$. Les zéros de $f'$ où le graphe traverse l'axe donnent les extrema relatifs de $f$ ($+$ à $-$ = max ; $-$ à $+$ = min). Les extrema locaux de $f'$ (où $f''=0$ change de signe) indiquent les points d'inflexion de $f$ : $f$ est concave haut quand $f'$ croît ($f''>0$) et concave bas quand $f'$ décroît ($f''<0$). L'aire algébrique sous $f'$ sur $[a,b]$ vaut la variation $f(b)-f(a)$. Exemple : si $f'(x)=x^2-1$, $f$ a un max en $-1$, un min en $1$ et un PI en $0$.
Mots-clés / Alias : lecture graphique, graphe de la dérivée, derivative graph, variation nette, extrema de $f'$.
