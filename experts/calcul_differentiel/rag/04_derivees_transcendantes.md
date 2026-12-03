# Dérivées des fonctions transcendantes

## Dérivée de la fonction exponentielle naturelle et de base quelconque
Pour une fonction dérivable $u(x)$ et une constante $a>0$ ($a\neq 1$), la dérivation en chaîne donne :
- $(e^u)' = e^u u'$ (en particulier $(e^x)' = e^x$).
- $(a^u)' = a^u \ln(a)\, u'$ (puisque $a^u = e^{u\ln a}$).

**Piège classique** : ne pas confondre la fonction exponentielle $a^x$ (variable à l'exposant, dérivée $a^x \ln a$) avec la fonction puissance $x^a$ (variable à la base, dérivée $a x^{a-1}$).
**Exemple** : $(3^{x^2})' = 3^{x^2} \ln(3)\cdot 2x = 2x\ln(3)\,3^{x^2}$.

Mots-clés / Alias : dérivée exponentielle, exponential derivative, base e, base a, règle en chaîne, a^x vs x^a, exp(u)

## Dérivée du logarithme naturel et du logarithme de base a
Pour une fonction dérivable $u(x)$ et une base $a>0$ ($a\neq 1$), les dérivées logarithmiques sont :
- $(\ln u)' = \frac{u'}{u}$ sur $u(x)>0$, et $(\ln|u|)' = \frac{u'}{u}$ sur $u(x)\neq 0$.
- $(\log_a |u|)' = \frac{u'}{u\ln a}$ sur $u(x)\neq 0$ (par changement de base $\log_a|u|=\frac{\ln|u|}{\ln a}$).

**Stratégie CÉGEP** : appliquer les lois des logarithmes ($\ln(AB)=\ln A+\ln B$, $\ln(A^k)=k\ln A$) avant de dériver pour éviter les dérivées de quotients complexes.
**Exemple** : $(\ln\sqrt{x^2+1})' = \left(\frac{1}{2}\ln(x^2+1)\right)' = \frac{x}{x^2+1}$.

Mots-clés / Alias : dérivée logarithme naturel, natural log derivative, log base a, ln|u|, domaine logarithmique, lois des logarithmes

## Dérivation logarithmique pour puissances variables et produits complexes
La dérivation logarithmique s'applique aux formes $y = f(x)^{g(x)}$ (avec $f(x)>0$) ainsi qu'aux produits ou quotients de plusieurs facteurs. On pose $\ln|y|$ (ou $\ln y$ si $y>0$), on décompose grâce aux lois des logarithmes, on dérive implicitement ($\frac{y'}{y}$), puis on isole $y'$.

Pour $y = f(x)^{g(x)}$, écrire $\ln y = g(x)\ln f(x)$ donne $y' = f(x)^{g(x)}\left[g'(x)\ln f(x) + g(x)\frac{f'(x)}{f(x)}\right]$.
**Exemple** : pour $y = x^x$ ($x>0$), $\ln y = x\ln x$, donc $\frac{y'}{y} = \ln x + 1$, d'où $(x^x)' = x^x(\ln x + 1)$.

Mots-clés / Alias : dérivation logarithmique, logarithmic differentiation, x^x, f(x)^g(x), puissance variable, dérivée implicite, ln|y|

## Fonctions hyperboliques : définitions et dérivées
Les fonctions hyperboliques sont définies sur $\mathbb{R}$ par $\sinh x = \frac{e^x-e^{-x}}{2}$, $\cosh x = \frac{e^x+e^{-x}}{2}$ et $\tanh x = \frac{\sinh x}{\cosh x}$, avec $\cosh^2 x - \sinh^2 x = 1$.

Pour $u(x)$ dérivable, les six dérivées sont :
- $(\sinh u)' = (\cosh u)u'$, $(\cosh u)' = (\sinh u)u'$
- $(\tanh u)' = (\text{sech}^2 u)u'$, $(\coth u)' = -(\text{csch}^2 u)u'$
- $(\text{sech}\,u)' = -(\text{sech}\,u\tanh u)u'$, $(\text{csch}\,u)' = -(\text{csch}\,u\coth u)u'$

**Piège des signes** : contrairement à la trigonométrie, $(\cosh x)' = +\sinh x$ et $(\text{sech}\,x)' < 0$ pour $x>0$. **Exemple** : $(\cosh(3x))' = 3\sinh(3x)$.

Mots-clés / Alias : fonctions hyperboliques, hyperbolic functions, sinh, cosh, tanh, sech csch coth, identité hyperbolique

## Dérivées des fonctions hyperboliques inverses
Les fonctions hyperboliques inverses possèdent des expressions logarithmiques explicites et des dérivées algébriques (pour $u(x)$ dérivable) :
- $(\text{arcsinh}\,u)' = \frac{u'}{\sqrt{u^2+1}}$, domaine $u\in\mathbb{R}$, forme $\ln(u+\sqrt{u^2+1})$.
- $(\text{arccosh}\,u)' = \frac{u'}{\sqrt{u^2-1}}$, dérivabilité stricte $u>1$ (domaine $u\ge 1$), forme $\ln(u+\sqrt{u^2-1})$.
- $(\text{arctanh}\,u)' = \frac{u'}{1-u^2}$, domaine strict $|u|<1$, forme $\frac{1}{2}\ln\left(\frac{1+u}{1-u}\right)$.

**Exemple** : $(\text{arcsinh}(2x))' = \frac{2}{\sqrt{4x^2+1}}$.

Mots-clés / Alias : hyperboliques inverses, inverse hyperbolic derivatives, arcsinh, arccosh, arctanh, argsh, argch, argth

## Limites remarquables associées à e et aux logarithmes
En analyse différentielle, plusieurs limites fondamentales impliquent la constante $e$ et le logarithme naturel :
- $\lim_{x\to 0}\frac{e^x-1}{x} = 1$ et $\lim_{x\to 0}\frac{\ln(1+x)}{x} = 1$.
- $\lim_{n\to\infty}\left(1+\frac{k}{n}\right)^n = e^k$ (taux continu).

**Croissances comparées** (pour $a>0, b>0$) : l'exponentielle domine toute puissance, qui domine tout logarithme :
- $\lim_{x\to\infty}\frac{(\ln x)^b}{x^a} = 0$, $\lim_{x\to\infty}\frac{x^a}{e^{bx}} = 0$ et $\lim_{x\to 0^+} x^a \ln x = 0$.

**Exemple** : $\lim_{x\to\infty}\frac{x^5}{e^{0{,}1x}} = 0$.

Mots-clés / Alias : limites remarquables, nombre e, croissance comparée, exponential growth, ln(1+x)/x, (e^x-1)/x, (1+k/n)^n
