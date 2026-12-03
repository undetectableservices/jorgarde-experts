# Optimisation appliquée

## Protocole rigoureux de résolution d'un problème d'optimisation
Un problème d'optimisation cherche le maximum ou le minimum absolu d'une grandeur soumise à une contrainte. Le protocole suit six étapes : 1) tracer un schéma et définir les variables avec unités ; 2) écrire la fonction objectif $Q$ ; 3) poser l'équation de contrainte ; 4) substituer pour exprimer $Q$ en une seule variable $x$ ; 5) fixer le domaine physique $I$ ; 6) résoudre $Q'(x)=0$ dans $I$, justifier l'extremum absolu et conclure avec unités. Exemple : maximiser $A=xy$ sous $2x+2y=40$ donne $A(x)=x(20-x)$ sur $[0,20]$, max absolu en $x=10$.
Mots-clés / Alias : optimization problem, fonction objectif, contrainte, domaine physique, extremum absolu, modélisation.

## Justification de l'extremum absolu sur intervalle ouvert ou semi-ouvert
En optimisation appliquée, le domaine physique $I$ est souvent ouvert ou semi-ouvert (ex. $]0,+\infty[$), ce qui exclut la méthode de l'intervalle fermé. Pour prouver qu'un unique nombre critique $c \in I$ donne l'extremum absolu d'une fonction continue $f$, le test de l'extremum absolu unique vérifie le signe global de $f'$ : si $f'>0$ sur $I\cap]-\infty,c[$ et $f'<0$ sur $I\cap]c,+\infty[$, $f(c)$ est le max absolu (inverse pour min). On peut aussi comparer $f(c)$ aux limites aux bornes ouvertes. Exemple : $f(x)=x+4/x$ sur $]0,+\infty[$ a $f'(x)=1-4/x^2<0$ sur $]0,2[$ puis $>0$ sur $]2,+\infty[$ : min absolu en $x=2$.
Mots-clés / Alias : absolute extrema test, intervalle ouvert, extremum absolu unique, limites aux bornes, justification.

## Optimisation géométrique : aires, périmètres et volumes
L'optimisation géométrique relie aire, périmètre ou volume à une contrainte dimensionnelle. Trois classiques au CÉGEP : 1) enclos rectangulaire contre un mur ($2x+y=L$ fixé, max $A=xy$) donne $y=2x$ ; 2) cylindre fermé de volume fixé $V=\pi r^2 h$ minimisant l'aire $A(r)=2\pi r^2+2\pi rh=2\pi r^2+2V/r$ donne $A'(r)=4\pi r-2V/r^2=0 \implies h=2r$ ; 3) boîte ouverte découpée d'une feuille $L\times W$ par carrés de côté $x$ maximise $V(x)=x(L-2x)(W-2x)$ sur $[0,\min(L,W)/2]$. Chaque solution exige de valider le critique dans le domaine physique.
Mots-clés / Alias : geometric optimization, cylindre aire minimale, boîte découpée, enclos rectangulaire, $V=\pi r^2 h$.

## Optimisation de distances et loi de Snell-Descartes
Pour minimiser la distance $D(x)=\sqrt{(x-x_0)^2+(f(x)-y_0)^2}$ d'un point $(x_0,y_0)$ à une courbe $y=f(x)$, on minimise $S(x)=D(x)^2$ afin d'éviter la racine carrée : $u\mapsto\sqrt{u}$ étant croissante pour $u\ge 0$, $D$ et $S$ ont le même minimum. Pour minimiser le temps de trajet $T(x)=\frac{\sqrt{a^2+x^2}}{v_1}+\frac{\sqrt{b^2+(L-x)^2}}{v_2}$ entre deux milieux de vitesses $v_1,v_2$, $T'(x)=0$ mène à $\frac{\sin\theta_1}{v_1}=\frac{\sin\theta_2}{v_2}$ (Snell-Descartes). Exemple : point de $y=x^2$ proche de $(0,1)$ : $S(x)=x^2+(x^2-1)^2$, $S'(x)=2x(2x^2-1)=0$ donne $x=0$ (max local, $S=1$) et $x=\pm 1/\sqrt{2}$ (min absolus, $S=3/4$).
Mots-clés / Alias : distance minimale, Snell-Descartes, principe de Fermat, temps minimal, minimiser $D^2$, shortest distance.

## Optimisation économique : coût, revenu et profit marginal
Pour $q$ unités produites, on modélise le coût total $C(q)$, le revenu $R(q)=q\,p(q)$ et le profit $P(q)=R(q)-C(q)$. Le coût marginal $C'(q)$ et le revenu marginal $R'(q)$ approchent la variation liée à une unité supplémentaire. Le profit est maximal aux critiques où $P'(q)=0$, soit $R'(q)=C'(q)$ (avec $P''(q)<0$). Le coût moyen $\bar{C}(q)=C(q)/q$ atteint son minimum quand $\bar{C}'(q)=\frac{qC'(q)-C(q)}{q^2}=0$, donc lorsque $C'(q)=\bar{C}(q)$. Exemple : pour $C(q)=100+4q+q^2$, $\bar{C}(q)=100/q+4+q$ est minimal à $q=10$, où $C'(10)=\bar{C}(10)=24$.
Mots-clés / Alias : marginal cost, marginal revenue, coût marginal, revenu marginal, profit maximal, coût moyen minimal.
