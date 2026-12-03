# Définition de la dérivée et taux de variation

## Taux de variation moyen et taux de variation instantané
Sur un intervalle $[a,b]$ ($a \neq b$), le taux de variation moyen (TVM) d'une fonction $f$ mesure la pente de la droite sécante passant par $(a,f(a))$ et $(b,f(b))$ : $\text{TVM} = \frac{f(b)-f(a)}{b-a}$. Le taux de variation instantané (TVI) en $x = a$ est la limite du TVM quand $b \to a$ (ou $\Delta x \to 0$) et représente la pente de la droite tangente au point $(a,f(a))$. Les unités du TVM et du TVI sont toujours les unités de $y$ divisées par celles de $x$. Exemple : si une position $s(t)=5t^2$ est en mètres et $t$ en secondes, $\text{TVM}_{[1,3]} = 20\text{ m/s}$ et $\text{TVI}_{t=1} = 10\text{ m/s}$.
Mots-clés / Alias : taux de variation moyen, TVM, taux de variation instantané, pente sécante, pente tangente, average rate of change, instantaneous rate

## Définition de la dérivée par la limite du taux d'accroissement
La fonction dérivée $f'(x)$ associe à chaque $x$ où la limite existe la limite du taux d'accroissement : $f'(x) = \lim_{h \to 0} \frac{f(x+h)-f(x)}{h}$. En un point fixe $a$, on utilise aussi la forme équivalente $f'(a) = \lim_{x \to a} \frac{f(x)-f(a)}{x-a}$. Une fonction $f$ est dérivable en $a$ si et seulement si les dérivées latérales $f'_-(a) = \lim_{h \to 0^-} \frac{f(a+h)-f(a)}{h}$ et $f'_+(a) = \lim_{h \to 0^+} \frac{f(a+h)-f(a)}{h}$ sont toutes deux finies et égales. Exemple : pour $f(x)=x^2$, $f'(x)=\lim_{h \to 0}\frac{(x+h)^2-x^2}{h}=\lim_{h \to 0}(2x+h)=2x$.
Mots-clés / Alias : définition de la dérivée, taux d'accroissement, dérivées latérales, quotient différentiel, difference quotient, derivative definition

## Équations de la droite tangente et de la droite normale
Si $f$ est dérivable en $a$, la droite tangente à la courbe $y=f(x)$ au point $P(a,f(a))$ a pour pente $m_T = f'(a)$ et pour équation $y - f(a) = f'(a)(x - a)$. La droite normale est perpendiculaire à la tangente en $P$ : si $f'(a) \neq 0$, sa pente vaut $m_N = -\frac{1}{f'(a)}$ et son équation est $y - f(a) = -\frac{1}{f'(a)}(x - a)$. Cas particuliers : si $f'(a)=0$, la tangente est horizontale ($y=f(a)$) et la normale est verticale ($x=a$); si la tangente est verticale ($x=a$), la normale est horizontale ($y=f(a)$). Exemple : pour $y=x^2$ en $(1,1)$, tangente $y=2x-1$ et normale $y=-\frac{1}{2}x+\frac{3}{2}$.
Mots-clés / Alias : droite tangente, droite normale, pente perpendiculaire, tangente horizontale, tangente verticale, tangent line, normal line

## Lien entre dérivabilité et continuité
Toute fonction dérivable en un point $a$ est nécessairement continue en $a$ (dérivable $\Rightarrow$ continue). Par contraposée, une fonction discontinue en $a$ n'est jamais dérivable en $a$. La réciproque est toutefois fausse : $f(x) = |x|$ est continue en $0$, mais $f'_-(0)=-1 \neq f'_+(0)=1$. On recense quatre cas de non-dérivabilité en $a$ : (1) discontinuité en $a$, (2) point anguleux (dérivées latérales finies distinctes, ex. $|x|$), (3) point de rebroussement (limites $+\infty$ et $-\infty$, ex. $x^{2/3}$ en $0$), (4) tangente verticale (limites égales à $+\infty$ ou $-\infty$, ex. $\sqrt[3]{x}$ en $0$).
Mots-clés / Alias : dérivabilité et continuité, point anguleux, rebroussement, tangente verticale, cusp, corner, differentiability implies continuity

## Notations différentielles et dérivées d'ordre supérieur
La dérivée d'une fonction $y=f(x)$ se note $f'(x)$ ou $y'$ (Lagrange) et $\frac{dy}{dx}$ ou $\frac{df}{dx}$ (Leibniz), évaluée en $a$ par $f'(a)$ ou $\left.\frac{dy}{dx}\right|_{x=a}$. Dériver successivement produit les dérivées d'ordre supérieur : $f''(x) = \frac{d^2y}{dx^2}$, $f'''(x) = \frac{d^3y}{dx^3}$ et $f^{(n)}(x) = \frac{d^ny}{dx^n}$. En cinématique rectiligne, à partir de la position $s(t)$, la vitesse vaut $v(t)=s'(t)$ et l'accélération $a(t)=v'(t)=s''(t)$. Un mobile accélère (sa vitesse scalaire $|v(t)|$ augmente) lorsque $v(t)$ et $a(t)$ sont de même signe, soit $v(t)a(t) > 0$, et ralentit si $v(t)a(t) < 0$.
Mots-clés / Alias : notation de Leibniz, notation de Lagrange, dérivées d'ordre supérieur, cinématique, vitesse accélération, higher-order derivatives
