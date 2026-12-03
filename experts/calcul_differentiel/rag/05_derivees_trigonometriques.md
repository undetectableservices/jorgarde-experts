# Dérivées des fonctions trigonométriques

## Limites trigonométriques fondamentales
Les limites trigonométriques fondamentales exigent que l'angle $\theta$ soit exprimé en **radians** :
- $\lim_{\theta\to 0}\frac{\sin\theta}{\theta} = 1$ et $\lim_{\theta\to 0}\frac{\tan\theta}{\theta} = 1$.
- $\lim_{\theta\to 0}\frac{1-\cos\theta}{\theta} = 0$ et $\lim_{\theta\to 0}\frac{1-\cos\theta}{\theta^2} = \frac{1}{2}$.

**Piège classique** : à l'infini, $\lim_{x\to\infty}\frac{\sin x}{x} = 0$ (par le théorème des gendarmes, car $-1\le\sin x\le 1$) et non $1$.
**Exemple** : $\lim_{x\to 0}\frac{\sin(5x)}{2x} = \frac{5}{2}\lim_{x\to 0}\frac{\sin(5x)}{5x} = \frac{5}{2}$.

Mots-clés / Alias : limites trigonométriques, trigonometric limits, sin(x)/x, (1-cos(x))/x, radians, théorème des gendarmes

## Dérivées de sinus, cosinus et tangente
Lorsque l'angle $u(x)$ est en **radians** et dérivable, les trois dérivées trigonométriques de base suivent la règle en chaîne :
- $(\sin u)' = (\cos u)\,u'$, valide sur tout $u\in\mathbb{R}$.
- $(\cos u)' = -(\sin u)\,u'$, valide sur tout $u\in\mathbb{R}$.
- $(\tan u)' = (\sec^2 u)\,u' = \frac{u'}{\cos^2 u}$, valide pour $u\neq \frac{\pi}{2}+k\pi$ ($k\in\mathbb{Z}$).

En degrés, un facteur parasite $\frac{\pi}{180}$ apparaîtrait devant chaque dérivée.
**Exemple** : $(\tan(3x^2))' = 6x\sec^2(3x^2)$.

Mots-clés / Alias : dérivée sinus, dérivée cosinus, dérivée tangente, sine cosine tangent derivative, sec^2, radians

## Dérivées de cotangente, sécante et cosécante
Pour une fonction dérivable $u(x)$ en radians, les dérivées des fonctions trigonométriques réciproques (au sens multiplicatif) sont :
- $(\cot u)' = -(\csc^2 u)\,u'$, domaine $u\neq k\pi$ ($k\in\mathbb{Z}$).
- $(\sec u)' = (\sec u\tan u)\,u'$, domaine $u\neq \frac{\pi}{2}+k\pi$.
- $(\csc u)' = -(\csc u\cot u)\,u'$, domaine $u\neq k\pi$.

**Mnémotechnique** : toute « co-fonction » ($\cos, \cot, \csc$) possède un signe négatif dans sa dérivée.
**Exemple** : $(\sec(4x))' = 4\sec(4x)\tan(4x)$.

Mots-clés / Alias : dérivée cotangente, dérivée sécante, dérivée cosécante, cot sec csc derivative, co-fonctions négatives

## Dérivées de arcsin et arccos
Les fonctions $\arcsin u$ (image $[-\frac{\pi}{2},\frac{\pi}{2}]$) et $\arccos u$ (image $[0,\pi]$) ont pour domaine $[-1,1]$ et sont dérivables sur l'intervalle ouvert $]-1,1[$ (tangentes verticales en $u=\pm 1$).

Pour $u(x)$ dérivable avec $|u(x)|<1$ :
- $(\arcsin u)' = \frac{u'}{\sqrt{1-u^2}}$
- $(\arccos u)' = -\frac{u'}{\sqrt{1-u^2}}$

Ces deux dérivées sont opposées car $\arcsin u + \arccos u = \frac{\pi}{2}$.
**Exemple** : $(\arcsin(x^2))' = \frac{2x}{\sqrt{1-x^4}}$ pour $|x|<1$.

Mots-clés / Alias : dérivée arcsin, dérivée arccos, inverse sine cosine derivative, sin^-1, cos^-1, trigonométrique inverse

## Dérivées de arctan et arccot
Les fonctions $\arctan u$ (image $]-\frac{\pi}{2},\frac{\pi}{2}[$) et $\text{arccot}\,u$ (image $]0,\pi[$) sont définies et dérivables sur tout $\mathbb{R}$.

Pour toute fonction dérivable $u(x)$ :
- $(\arctan u)' = \frac{u'}{1+u^2}$
- $(\text{arccot}\,u)' = -\frac{u'}{1+u^2}$

**Asymptotes horizontales** : $\lim_{x\to+\infty}\arctan x = \frac{\pi}{2}$ et $\lim_{x\to-\infty}\arctan x = -\frac{\pi}{2}$ (pour $\text{arccot}\,x$ : $0$ en $+\infty$ et $\pi$ en $-\infty$).
**Exemple** : $(\arctan(e^x))' = \frac{e^x}{1+e^{2x}}$.

Mots-clés / Alias : dérivée arctan, dérivée arccot, inverse tangent cotangent derivative, tan^-1, cot^-1, asymptotes pi/2

## Dérivées de arcsec et arccsc
Les fonctions $\text{arcsec}\,u$ et $\text{arccsc}\,u$ ont pour domaine $|u|\ge 1$ et sont dérivables pour $|u|>1$. Selon la convention moderne (image $[0,\pi]\setminus\{\frac{\pi}{2}\}$ pour $\text{arcsec}$), pour $u(x)$ dérivable avec $|u(x)|>1$ :
- $(\text{arcsec}\,u)' = \frac{u'}{|u|\sqrt{u^2-1}}$ et $(\text{arccsc}\,u)' = -\frac{u'}{|u|\sqrt{u^2-1}}$.

**Attention manuels CÉGEP** : certains manuels choisissent l'image $[0,\frac{\pi}{2}[\cup[\pi,\frac{3\pi}{2}[$, ce qui supprime la valeur absolue ($u\sqrt{u^2-1}$).
**Exemple** : $(\text{arcsec}(3x))' = \frac{3}{|3x|\sqrt{9x^2-1}} = \frac{1}{|x|\sqrt{9x^2-1}}$.

Mots-clés / Alias : dérivée arcsec, dérivée arccsc, inverse secant cosecant derivative, sec^-1, csc^-1, valeur absolue |u|
