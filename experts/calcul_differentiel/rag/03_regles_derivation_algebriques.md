# Règles algébriques de dérivation

## Linéarité et dérivée d'une constante
La dérivation est une opération linéaire sur l'ensemble des fonctions dérivables. Pour toute constante réelle $c$ et toutes fonctions dérivables $f$ et $g$ : la dérivée d'une constante est nulle, $(c)' = 0$; une constante multiplicative sort de la dérivée, $(cf)'(x) = c f'(x)$; et la dérivée d'une somme ou différence égale la somme ou différence des dérivées, $(f \pm g)'(x) = f'(x) \pm g'(x)$. Ces règles permettent de dériver terme à terme toute combinaison linéaire et tout polynôme. Exemple : si $h(x) = 4x^3 - 7x + 9$, alors $h'(x) = 4(3x^2) - 7(1) + 0 = 12x^2 - 7$.
Mots-clés / Alias : linéarité de la dérivée, dérivée constante, règle de la somme, constante multiplicative, linearity of differentiation, constant rule

## Règle de la puissance pour tout exposant réel
Pour tout exposant réel $n \in \mathbb{R}$, la règle de la puissance établit que $\frac{d}{dx}(x^n) = n x^{n-1}$ sur le domaine de dérivabilité approprié. La règle de la puissance s'applique aux exposants entiers positifs, négatifs et fractionnaires après réécriture sous forme $x^n$. Cas usuels indispensables : $(\sqrt{x})' = (x^{1/2})' = \frac{1}{2\sqrt{x}}$ (dérivable sur $]0,+\infty[$, non dérivable en $0$) et $\left(\frac{1}{x}\right)' = (x^{-1})' = -\frac{1}{x^2}$ (dérivable sur $\mathbb{R}\setminus\{0\}$). Exemple : si $f(x) = \frac{3}{\sqrt[3]{x^2}} = 3x^{-2/3}$, alors $f'(x) = -2x^{-5/3} = -\frac{2}{\sqrt[3]{x^5}}$ pour $x \neq 0$.
Mots-clés / Alias : règle de la puissance, exposant réel, dérivée racine carrée, dérivée 1/x, power rule, domaine de dérivabilité

## Règle du produit de Leibniz
Si deux fonctions $f$ et $g$ sont dérivables en $x$, leur produit $fg$ est dérivable en $x$ et vérifie la règle du produit de Leibniz : $(fg)' = f'g + fg'$. Piège fréquent : la dérivée d'un produit n'est JAMAIS le produit des dérivées, soit $(fg)' \neq f'g'$. Pour un produit de trois fonctions dérivables $f, g, h$, la règle se généralise par associativité : $(fgh)' = f'gh + fg'h + fgh'$. Lorsque l'un des facteurs est un polynôme simple, développer avant de dériver peut parfois être plus rapide. Exemple : pour $y = (x^2+1)\sqrt{x}$, $y' = 2x\sqrt{x} + (x^2+1)\frac{1}{2\sqrt{x}} = \frac{5x^2+1}{2\sqrt{x}}$.
Mots-clés / Alias : règle du produit, Leibniz product rule, dérivée de fg, produit de trois facteurs, piège dérivée produit

## Règle du quotient
Si $f$ et $g$ sont dérivables en $x$ avec $g(x) \neq 0$, le quotient $f/g$ est dérivable en $x$ et obéit à la règle du quotient : $\left(\frac{f}{g}\right)' = \frac{f'g - fg'}{g^2}$. L'ordre au numérateur est strictement non commutatif à cause du signe moins : inverser $f'g$ et $fg'$ change le signe du résultat. Cas particulier utile avec une constante $c$ au numérateur : $\left(\frac{c}{g}\right)' = \frac{-c g'}{g^2}$, souvent plus rapide via $(c g^{-1})'$. Exemple : pour $q(x) = \frac{2x-1}{x^2+3}$, $q'(x) = \frac{2(x^2+3) - (2x-1)(2x)}{(x^2+3)^2} = \frac{-2x^2+2x+6}{(x^2+3)^2}$.
Mots-clés / Alias : règle du quotient, dérivée de f/g, quotient rule, dérivée c/g, non-commutativité numérateur

## Règle de dérivation en chaîne pour les fonctions composées
Si $g$ est dérivable en $x$ et $f$ est dérivable en $u = g(x)$, la fonction composée $f \circ g$ est dérivable en $x$ et $(f \circ g)'(x) = f'(g(x)) \cdot g'(x)$. En notation de Leibniz, avec $y = f(u)$ et $u = g(x)$, on écrit $\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$. Cas fondamental (puissance composée) : $(u^n)' = n u^{n-1} u'$. Pour une composition multiple $f(g(h(x)))$, on dérive de l'extérieur vers l'intérieur en multipliant chaque maillon : $f'(g(h(x))) \cdot g'(h(x)) \cdot h'(x)$. Exemple : si $y = (3x^2+1)^5$, alors $y' = 5(3x^2+1)^4(6x) = 30x(3x^2+1)^4$.
Mots-clés / Alias : règle de dérivation en chaîne, fonctions composées, chain rule, notation de Leibniz, dérivée u^n, composition multiple

## Dérivation des fonctions définies par morceaux
Pour dériver une fonction $f$ définie par morceaux, on applique les règles usuelles sur chaque sous-intervalle ouvert, puis on étudie chaque point de jonction $x = a$. Étape obligatoire : vérifier la continuité en $a$ ($\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = f(a)$) avant de comparer les dérivées latérales $f'_-(a)$ et $f'_+(a)$. Piège classique : deux branches peuvent avoir des pentes latérales égales malgré une discontinuité de saut, auquel cas $f'(a)$ n'existe pas. Exemple : $f(x)=2x$ ($x<1$) et $f(x)=2x+5$ ($x\ge 1$) a des pentes égales ($2=2$), mais $f$ est discontinue en $1$, donc non dérivable en $1$.
Mots-clés / Alias : fonction par morceaux, jonction, dérivées latérales, discontinuité de saut, piecewise derivative, raccordement
