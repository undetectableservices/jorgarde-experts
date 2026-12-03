# Dérivation implicite et taux de variation liés

## Principe de la dérivation implicite
La dérivation implicite trouve $y'=dy/dx$ quand une relation $F(x,y)=0$ définit $y$ comme fonction dérivable de $x$ sans l'isoler. On dérive les deux membres par rapport à $x$ en appliquant la règle de chaîne $\frac{d}{dx}[g(y)]=g'(y)y'$, puis on regroupe les termes en $y'$ pour isoler $y'$. Pour la dérivée seconde $y''$, on dérive $y'$ par rapport à $x$ et on substitue l'expression de $y'$.
Exemple : $x^2+y^2=25$ donne $2x+2yy'=0$, donc $y'=-x/y$. En dérivant : $y''=-(y-xy')/y^2=-25/y^3$.
Mots-clés / Alias : dérivation implicite, implicit differentiation, F(x,y)=0, dy/dx, règle de chaîne, dérivée seconde implicite, tangente implicite

## Dérivée d'une fonction réciproque (théorème de la fonction inverse)
Si $f$ est bijective et dérivable sur un intervalle avec $f'(x_0)\neq 0$ où $y_0=f(x_0)$, alors la réciproque $f^{-1}$ est dérivable en $y_0$ et vérifie $(f^{-1})'(y_0)=\frac{1}{f'(x_0)}=\frac{1}{f'(f^{-1}(y_0))}$. Piège fréquent : évaluer $f'(y_0)$ au lieu de trouver d'abord l'antécédent $x_0$ tel que $f(x_0)=y_0$. Géométriquement, les pentes aux points symétriques $(x_0,y_0)$ et $(y_0,x_0)$ sont inverses.
Exemple : pour $f(x)=x^3+x$, on veut $(f^{-1})'(2)$. On résout $x^3+x=2 \Rightarrow x_0=1$, puis $f'(x)=3x^2+1$ donne $(f^{-1})'(2)=1/f'(1)=1/4$.
Mots-clés / Alias : fonction réciproque, inverse function theorem, (f^-1)'(y0), dérivée de l'inverse, bijection, antécédent, symétrie y=x

## Dérivation de courbes paramétriques
Une courbe paramétrique $x=f(t)$, $y=g(t)$ avec $f,g$ dérivables et $f'(t)\neq 0$ admet une pente $\frac{dy}{dx}=\frac{dy/dt}{dx/dt}=\frac{g'(t)}{f'(t)}$. La dérivée seconde vaut $\frac{d^2y}{dx^2}=\frac{d(dy/dx)/dt}{dx/dt}$ ; piège critique : $\frac{d^2y}{dx^2}\neq\frac{g''(t)}{f''(t)}$. Une tangente est horizontale si $g'(t)=0$ et $f'(t)\neq 0$, et verticale si $f'(t)=0$ et $g'(t)\neq 0$.
Exemple : $x=t^2$, $y=t^3$ donne $dy/dx=3t^2/(2t)=\frac{3}{2}t$ ($t\neq 0$), puis $d^2y/dx^2=(3/2)/(2t)=3/(4t)$.
Mots-clés / Alias : courbe paramétrique, parametric differentiation, dy/dx, d2y/dx2, tangente horizontale, tangente verticale, concavité paramétrique

## Méthodologie générale des taux de variation liés
Un problème de taux de variation liés relie les dérivées temporelles ($dx/dt$, $dy/dt$, $dV/dt$) de grandeurs dépendantes du temps $t$. Protocole en 5 étapes : 1) schématiser et nommer les variables ; 2) noter taux connus et cherchés avec leur signe ($+$ si croissance, $-$ si décroissance) ; 3) établir l'équation reliant les variables ; 4) dériver implicitement par rapport à $t$ ; 5) substituer les valeurs de l'instant donné. Règle critique : ne jamais substituer une quantité variable avant de dériver.
Exemple : si $A=\pi r^2$, on dérive $dA/dt=2\pi r\,dr/dt$ avant d'insérer $r=5$.
Mots-clés / Alias : taux de variation liés, related rates, dérivation par rapport au temps, signe du taux, protocole 5 étapes, substitution après dérivation

## Problèmes classiques de taux liés géométriques
Les problèmes géométriques de taux liés combinent relations métriques et dérivation temporelle en maintenant une cohérence stricte d'unités (cm, m, s, min). Modèles clés : échelle glissant contre un mur ($x^2+y^2=L^2 \Rightarrow x\,dx/dt+y\,dy/dt=0$) ; sphère ($V=\frac{4}{3}\pi r^3$, $A=4\pi r^2$) ; ombres et cône ($V=\frac{1}{3}\pi r^2 h$), où les triangles semblables expriment $r$ en fonction de $h$ avant dérivation.
Exemple : un cône de rayon $R=3$ et hauteur $H=6$ vérifie $r=h/2$, donc $V=\frac{\pi}{12}h^3$ et $dV/dt=\frac{\pi}{4}h^2\,dh/dt$.
Mots-clés / Alias : taux liés géométriques, échelle glissante, volume du cône, triangles semblables, sphère, problème d'ombre, cohérence d'unités

## Taux liés trigonométriques et angulaires
Lorsque le taux recherché ou donné concerne un angle $\theta(t)$, la relation utilise un rapport trigonométrique ($\tan\theta=y/x$, $\sin\theta$, $\cos\theta$) ou la loi des cosinus $c^2=a^2+b^2-2ab\cos\theta$. Contrainte absolue : les dérivées trigonométriques exigent que $\theta$ soit en radians et $d\theta/dt$ en rad/unité de temps (convertir les degrés via $\pi/180$).
Exemple : une caméra suit une fusée à $x=400\,\text{m}$ ; $\tan\theta=y/400$ donne $\sec^2\theta\,d\theta/dt=\frac{1}{400}dy/dt$. À $y=300\,\text{m}$ et $dy/dt=200\,\text{m/s}$, $\cos\theta=4/5$, donc $d\theta/dt=0{,}32\,\text{rad/s}$.
Mots-clés / Alias : taux liés trigonométriques, vitesse angulaire, angular rate, tan theta, loi des cosinus, radians par seconde, sec^2 theta
