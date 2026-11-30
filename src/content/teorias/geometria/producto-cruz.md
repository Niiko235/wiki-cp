---
autores: ["Hector Echeverry"]
titulo: "Producto Cruz"
fechaEscrito: 2026-11-20
fechaUltimaActualizacion: 2026-11-27
complejidad: \mathcal{O}(1)
prerequisitos: 
    - urlTema: ./representacion-punto-vetor-2d-md 
      nombreTema: Representacion de puntos y vectores en 2D
problemas: 
    - nombrePlataforma: CSES
      nombreProblema: Point Location Test
      nivelProblema: Bronce
      urlProblema: https://cses.fi/problemset/task/2189/
    - nombrePlataforma: CSES
      nombreProblema: Polygon Area
      nivelProblema: Bronce
      urlProblema: https://cses.fi/problemset/task/2191
    - nombrePlataforma: CSES
      nombreProblema: Line Segment Intersection
      nivelProblema: Plata
      urlProblema: https://cses.fi/problemset/task/2190
    - nombrePlataforma: Maratón Uniamazonia
      nombreProblema: Alumbrado
      nivelProblema: Plata
      urlProblema: https://github.com/Jaiderbr/UA-problems/blob/main/Alumbrado/alumbrado.pdf
    - nombrePlataforma: CSES
      nombreProblema: Point in Polygon
      nivelProblema: Plata
      urlProblema: https://cses.fi/problemset/task/2192
    - nombrePlataforma: CSES
      nombreProblema: Convex Hull
      nivelProblema: Oro
      urlProblema: https://cses.fi/problemset/task/2195
materialExtra:
    - tipoMaterialExtra: Video
      nombreMaterialExtra: "Producto cruz (vectorial): clase completa con ejercicios"
      urlMaterialExtra: https://www.youtube.com/watch?v=aPmh6aVGW-M
    - tipoMaterialExtra: Video
      nombreMaterialExtra: "Producto cruz, ¿de dónde sale la fórmula?"
      urlMaterialExtra: https://www.youtube.com/watch?v=7RpFjPEuybM
    - tipoMaterialExtra: Otro
      nombreMaterialExtra: "Wikipedia - Producto vectorial"
      urlMaterialExtra: https://es.wikipedia.org/wiki/Producto_vectorial
    - tipoMaterialExtra: Doc
      nombreMaterialExtra: "Khan Academy - Producto cruz"
      urlMaterialExtra: https://es.khanacademy.org/math/multivariable-calculus/thinking-about-multivariable-function/x786f2022:vectors-and-matrices/a/cross-products-mvc
---

## 💡 Planteamiento del problema que soluciona
 
Imagina que tienes una pared (completamente vertical o completamente horizontal) que va del punto $A$ al punto $B$, y establecemos un bombillo en el punto $Q$. Dado un punto $P$, ¿cómo sabemos si dicho punto es iluminado por el bombillo o si la luz es obstruida por la pared?
 
> Únicamente recibes las coordenadas $(x, y)$ de los puntos $A$, $B$, $Q$ y $P$. Se estipula que la pared no tiene ningún grosor.
 
<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 1rem; align-items: center;">

![Primera imagen](../../../assets/imgs/geometria/producto-cruz/producto-cruz-1.svg)
 
![Segunda imagen](../../../assets/imgs/geometria/producto-cruz/producto-cruz-2.svg)
 
</div>

> [!NOTE]
> Este problema está fuertemente inspirado en un problema que apareció en la maratón de programación que se realizó en la Universidad de la Amazonia el año 2025. Si quieren leer el problema original lo pueden encontrar [aquí](https://github.com/Jaiderbr/UA-problems/blob/main/Alumbrado/alumbrado.pdf).
 
### Mi primera idea
 
Honestamente, la primera solución que pensé fue trazar una recta del punto $Q$ a cada borde de la pared ($A$ y $B$). Eso me deja el límite de la luz, y solo debía evaluar la función de cada recta en la coordenada $x$ del punto ($f(x) = y$):
 
- Si **no** le da la luz (con la pared vertical), una recta dice que el punto está por debajo y la otra dice que está por encima.
- Si **sí** le da la luz, en ambas rectas está por encima, o en ambas está por debajo.
<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 1rem; align-items: center;">

![Tercera imagen](../../../assets/imgs/geometria/producto-cruz/producto-cruz-3.svg)
 
</div>

> [!NOTE]
> Piensa en dos funciones: una dibuja la recta que pasa por $Q$ y $A$, y la otra la recta que pasa por $Q$ y $B$. Cuando a cualquiera de ellas le entregamos la coordenada $x$ del punto $P$, el resultado es justo el punto rojo que ves marcado sobre cada recta: tiene la misma $x$ que $P$, pero una $y$ diferente. Contra esa $y$ evaluaría si $P$ está por encima o por debajo.
 
Pero, aunque podría funcionar, tiene complicaciones: punto flotante, falta de precisión y casos borde, como cuando la pendiente es indefinida (recta completamente vertical).
 
> [!WARNING]
> Para recordar, la pendiente es $m = \dfrac{y_1 - y_2}{x_1 - x_2}$. Si $x_1 = x_2$, estaríamos dividiendo entre $0$.
 
Necesitamos una forma de saber **de qué lado** está un punto sin dividir. Y para eso existe el producto cruz.
 
---
 
## 🧩 Explicación de requisitos
 
Para usar el producto cruz necesitamos representar **puntos y vectores**, ya que trabajamos con sus coordenadas. En particular, recuerda que el vector que va del punto $A$ al punto $B$ es:
 
$$\large \vec{AB} = B - A = [B_x - A_x, \; B_y - A_y]$$
 
---
 
## 📖 Definición
 
_Según Stewart (2026), el producto cruz constituye una forma de multiplicar dos vectores para obtener un tercer vector ortogonal a ambos, diferenciándose así del producto punto cuyo resultado es un escalar. La dirección del vector resultante sigue la regla de la mano derecha y su magnitud corresponde al área del paralelogramo delimitado por los vectores originales, calculada mediante el producto de sus longitudes y el seno del ángulo comprendido entre ellos._
 
> Stewart, K. (2026, 21 de octubre). Cross product. Encyclopædia Britannica. [LINK](https://www.britannica.com/science/cross-product)
 
Bueno, la definición no es nada agradable, pero para efectos prácticos digamos que el producto cruz **toma dos vectores en $3D$ y devuelve un tercer vector en $3D$** que es perpendicular a los dos primeros.
 
> [!IMPORTANT]
> El producto cruz que usamos aquí es para vectores $3D$ (no es necesario entender por qué para usarlo en programación). Más adelante verán cómo eso nos sirve en geometría $2D$.
 
---
 
## 🛠️ ¿Cómo se calcula?
 
### Paso 1: los dos vectores
 
Primero necesitamos dos vectores $3D$, el vector $A$ y el vector $B$:
 
$$
\large
\begin{aligned}
A &= [A_x, A_y, A_z] \\
B &= [B_x, B_y, B_z]
\end{aligned}
$$
 
### Paso 2: armar la matriz
 
Ahora debemos armar una matriz de $3 \times 3$:
 
$$
\large
\begin{vmatrix}
[-] & [-] & [-] \\
[-] & [-] & [-] \\
[-] & [-] & [-]
\end{vmatrix}
$$
 
Hay dos formas de hacerlo, y son muy similares: poner los elementos de $A$ y $B$ en la segunda y tercera **columna**, o en la segunda y tercera **fila**.
 
$$
\large
\begin{vmatrix}
[-] & A_x & B_x \\
[-] & A_y & B_y \\
[-] & A_z & B_z
\end{vmatrix}
\qquad \text{o} \qquad
\begin{vmatrix}
[-] & [-] & [-] \\
A_x & A_y & A_z \\
B_x & B_y & B_z
\end{vmatrix}
$$
 
### Paso 3: llenar los espacios vacíos
 
En cualquiera de los dos casos, el siguiente paso es sacar el determinante... Pero espera, nos quedan espacios vacíos en la matriz ._.
 
Esos espacios los llenamos con $\hat{i}$, $\hat{j}$ y $\hat{k}$: tres vectores de longitud $1$ que apuntan en la dirección de los ejes $X$, $Y$ y $Z$. El "sombrerito" indica justamente que son vectores de longitud $1$. Los escribimos de forma simbólica, solo la letra:
 
$$
\large
\begin{vmatrix}
\hat{i} & A_x & B_x \\
\hat{j} & A_y & B_y \\
\hat{k} & A_z & B_z
\end{vmatrix}
$$
 
### Paso 4: sacar el determinante
 
La forma más fácil de entenderlo es copiar las primeras dos columnas y pegarlas al final, lo que nos deja una matriz de $3 \times 5$.
 
**Las diagonales que suman** van hacia abajo y a la derecha. Empezamos en $\hat{i}$, luego en $A_x$ y luego en $B_x$ (cada color es una diagonal):
 
$$
\large
\begin{matrix}
\textcolor{#1e64b4}{\hat{i}} & \textcolor{#2f8548}{A_x} & \textcolor{#d9640f}{B_x} & \textcolor{gray}{\hat{i}} & \textcolor{gray}{A_x} \\
\textcolor{gray}{\hat{j}} & \textcolor{#1e64b4}{A_y} & \textcolor{#2f8548}{B_y} & \textcolor{#d9640f}{\hat{j}} & \textcolor{gray}{A_y} \\
\textcolor{gray}{\hat{k}} & \textcolor{gray}{A_z} & \textcolor{#1e64b4}{B_z} & \textcolor{#2f8548}{\hat{k}} & \textcolor{#d9640f}{A_z}
\end{matrix}
$$
 
$$
\large
\textcolor{#1e64b4}{(\hat{i} \cdot A_y \cdot B_z)} + \textcolor{#2f8548}{(A_x \cdot B_y \cdot \hat{k})} + \textcolor{#d9640f}{(B_x \cdot \hat{j} \cdot A_z)}
$$
 
**Las diagonales que restan** van hacia abajo y a la izquierda. Empezamos en $A_x$ (extremo derecho), luego en $\hat{i}$ (el de la derecha) y luego en $B_x$:
 
$$
\large
\begin{matrix}
\textcolor{gray}{\hat{i}} & \textcolor{gray}{A_x} & \textcolor{#d9640f}{B_x} & \textcolor{#2f8548}{\hat{i}} & \textcolor{#1e64b4}{A_x} \\
\textcolor{gray}{\hat{j}} & \textcolor{#d9640f}{A_y} & \textcolor{#2f8548}{B_y} & \textcolor{#1e64b4}{\hat{j}} & \textcolor{gray}{A_y} \\
\textcolor{#d9640f}{\hat{k}} & \textcolor{#2f8548}{A_z} & \textcolor{#1e64b4}{B_z} & \textcolor{gray}{\hat{k}} & \textcolor{gray}{A_z}
\end{matrix}
$$
 
$$
\large
\textcolor{#1e64b4}{(A_x \cdot \hat{j} \cdot B_z)} + \textcolor{#2f8548}{(\hat{i} \cdot B_y \cdot A_z)} + \textcolor{#d9640f}{(B_x \cdot A_y \cdot \hat{k})}
$$
 
### Paso 5: restar
 
Al primer resultado le restamos el segundo:
 
$$
\large
\begin{gathered}
(\hat{i} \cdot A_y \cdot B_z) + (A_x \cdot B_y \cdot \hat{k}) + (B_x \cdot \hat{j} \cdot A_z) \\
{} - \big( (A_x \cdot \hat{j} \cdot B_z) + (\hat{i} \cdot B_y \cdot A_z) + (B_x \cdot A_y \cdot \hat{k}) \big)
\end{gathered}
$$
 
Para romper el paréntesis, cambiamos los signos de adentro por el menos que está afuera:
 
$$
\large
\begin{gathered}
(\hat{i} \cdot A_y \cdot B_z) + (A_x \cdot B_y \cdot \hat{k}) + (B_x \cdot \hat{j} \cdot A_z) \\
{} - (A_x \cdot \hat{j} \cdot B_z) - (\hat{i} \cdot B_y \cdot A_z) - (B_x \cdot A_y \cdot \hat{k})
\end{gathered}
$$
 
### Paso 6: reorganizar y factorizar
 
Hay dos lugares donde se multiplica por $\hat{i}$, dos por $\hat{j}$ y dos por $\hat{k}$, y en cada pareja hay uno positivo y uno negativo. Pongámoslos cerca:
 
$$
\large
\begin{gathered}
(\hat{i} \cdot A_y \cdot B_z) - (\hat{i} \cdot B_y \cdot A_z) \\
{} + (B_x \cdot \hat{j} \cdot A_z) - (A_x \cdot \hat{j} \cdot B_z) \\
{} + (A_x \cdot B_y \cdot \hat{k}) - (B_x \cdot A_y \cdot \hat{k})
\end{gathered}
$$
 
Ahora es más fácil aplicar la propiedad distributiva:
 
$$
\large
\begin{gathered}
\hat{i} \, (A_y \cdot B_z - B_y \cdot A_z) \\
{} + \hat{j} \, (B_x \cdot A_z - A_x \cdot B_z) \\
{} + \hat{k} \, (A_x \cdot B_y - B_x \cdot A_y)
\end{gathered}
$$
 
---
 
## ✨ Del 3D al 2D
 
Y aquí vemos algo interesantísimo, y es lo más importante para entender por qué usamos el producto cruz en geometría $2D$ si es para vectores $3D$.
 
Un vector en $2D$ es lo mismo que un vector en $3D$ cuyo eje $Z$ es $0$. Cada posición me dice cuánto me desplazo en un eje:
 
| Vector | Eje $X$ | Eje $Y$ | Eje $Z$ |
|---|---|---|---|
| $[1, 1]$ | 1 a la derecha | 1 hacia arriba | (no existe) |
| $[1, 1, 0]$ | 1 a la derecha | 1 hacia arriba | no se mueve |
 
¿Por qué es esto importante? Porque si $A$ y $B$ eran vectores $2D$, entonces $A_z = 0$ y $B_z = 0$. Reemplacemos en nuestro resultado:
 
$$
\large
\begin{gathered}
\hat{i} \, (A_y \cdot 0 - B_y \cdot 0) \\
{} + \hat{j} \, (B_x \cdot 0 - A_x \cdot 0) \\
{} + \hat{k} \, (A_x \cdot B_y - B_x \cdot A_y)
\end{gathered}
$$
 
¡Las dos primeras líneas desaparecen! Así que el vector resultante es:
 
$$\large [\, 0, \;\; 0, \;\; A_x \cdot B_y - B_x \cdot A_y \,]$$
 
Es decir, **únicamente se mueve en el eje $Z$**. Esto concuerda con la definición: si dos vectores solo se mueven en los ejes $X$ y $Y$ (y no son colineales), un vector perpendicular a ambos solo puede moverse en el eje $Z$.
 
Llamemos $cruz(A, B)$ a ese único número que sobrevivió:
 
$$\Large \boxed{cruz(A, B) = A_x \cdot B_y - B_x \cdot A_y}$$
 
---
 
## 🧭 El signo: la razón de ser del producto cruz
 
Y ahora, la razón de por qué el producto cruz es de las operaciones más usadas en geometría computacional:
 
> [!IMPORTANTE]
> **El signo del resultado nos dice hacia qué lado está un vector con respecto al otro.**
 
Como $cruz(A, B)$ es un número, solo puede ser positivo, negativo o cero.
 
### ¿Por qué puede ser positivo o negativo?
 
Para verlo fácil, pongamos el vector $A$ acostado sobre el eje $X$, apuntando a la derecha: $A = [a, 0]$ con $a > 0$.
 
$$\large cruz(A, B) = a \cdot B_y - B_x \cdot 0 = a \cdot B_y$$
 
Como $a$ es positivo, el signo depende **únicamente** de $B_y$: si $B$ apunta hacia arriba es positivo, si apunta hacia abajo es negativo, y si está sobre la misma recta es cero.
 
Esto se mantiene aunque $A$ no esté sobre el eje $X$: si giramos los dos vectores al mismo tiempo, el resultado no cambia. Solo hay que pararse en el origen mirando en la dirección de $A$:
 
| Resultado | ¿Dónde está $B$ respecto a $A$? | Giro de $A$ hacia $B$ | El vector resultante... |
|:---:|:---:|:---:|:---:|
| $> 0$ | A la izquierda | Antihorario ↺ | sale de la pantalla ⊙ |
| $< 0$ | A la derecha | Horario ↻ | entra en la pantalla ⊗ |
| $= 0$ | Colineal | No hay un lado | es el vector nulo |
 
<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 1rem; align-items: center;">

![Resultado positivo](../../../assets/imgs/geometria/producto-cruz/producto-cruz-4.svg)
 
![Resultado negativo](../../../assets/imgs/geometria/producto-cruz/producto-cruz-5.svg)
 
![Resultado cero](../../../assets/imgs/geometria/producto-cruz/producto-cruz-6.svg)
 
</div>

La columna del vector resultante es la **regla de la mano derecha**: apunta los dedos en la dirección de $A$ y ciérralos hacia $B$ (por el giro más corto, el de menos de $180°$). El pulgar te muestra hacia dónde apunta el resultado.
 
> [!TIP]
> Para revisar tu mano: el eje $X$ cruz el eje $Y$ siempre es positivo y sale de la pantalla. Si te da hacia dentro, probablemente estás usando la izquierda ._.
 
También se ve en la fórmula:
 
$$\large cruz(A, B) = |A| \, |B| \sin(\theta)$$
 
Aquí $\theta$ es el ángulo medido desde $A$ hacia $B$ en sentido antihorario. Las magnitudes nunca son negativas, así que el signo lo pone el seno.
 
### El orden importa
 
$$\large cruz(A, B) = -cruz(B, A)$$
 
Si $B$ está a la izquierda de $A$, entonces $A$ está a la derecha de $B$.
 
### ¿Y si tenemos puntos en vez de vectores?
 
Dados tres puntos $A$, $B$ y $P$, queremos saber a qué lado de la recta que va de $A$ hacia $B$ está $P$. Armamos dos vectores que salgan del mismo punto:
 
$$\large u = B - A \qquad v = P - A$$
 
y miramos el signo de $cruz(u, v)$: positivo, $P$ está a la izquierda; negativo, a la derecha; cero, los tres puntos son colineales.
 
<div style="display: flex; flex-wrap: wrap; justify-content: center; gap: 1rem; align-items: center;">

![Tres puntos](../../../assets/imgs/geometria/producto-cruz/producto-cruz-7.svg)
 
</div>

A esto lo llamaremos $orientacion(A, B, P) = cruz(B - A, \; P - A)$. Sin divisiones ni pendientes.
 
---
 
## 🚀 Casos de uso
 
### 1. Saber hacia dónde se gira
 
Si caminas de $A$ a $B$ y luego vas hacia $P$, el signo de $orientacion(A, B, P)$ te dice si giraste a la izquierda ($+$), a la derecha ($-$) o seguiste derecho, o de regreso ($0$). Esta es la pieza central de **Convex Hull**.
 
### 2. Calcular áreas
 
El valor absoluto del producto cruz es el área del paralelogramo, así que el triángulo es la mitad:
 
$$\large \text{Área}_{ABP} = \frac{|orientacion(A, B, P)|}{2}$$
 
En el ejemplo de la imagen anterior: $\dfrac{11}{2} = 5.5$.
 
Para un polígono simple con vértices $P_0, P_1, \dots, P_{n-1}$ en orden (y $P_n = P_0$), sumamos los productos cruz de cada lado visto desde el origen:
 
$$\large \text{Área} = \frac{1}{2} \left| \sum_{i=0}^{n-1} cruz(P_i, P_{i+1}) \right|$$
 
> [!NOTE]
> Calcular un producto cruz es $\mathcal{O}(1)$, pero el área de un polígono es $\mathcal{O}(n)$ porque hacemos uno por cada lado.
 
### 3. Saber si dos segmentos se cruzan
 
Los segmentos $AB$ y $CD$ se cruzan en su interior cuando pasan **las dos** cosas:
 
- $C$ y $D$ quedan en lados distintos de la recta $AB$.
- $A$ y $B$ quedan en lados distintos de la recta $CD$.
"Lados distintos" significa que las dos orientaciones tienen signos opuestos. Si alguna da $0$, hay un punto colineal y toca revisar aparte si está **dentro** del segmento (su $x$ y su $y$ entre las de los extremos).
 
### 4. Volvamos al bombillo 💡
 
La luz va en línea recta de $Q$ a $P$. Entonces $P$ está en la sombra exactamente cuando **el segmento $QP$ se cruza con la pared $AB$**. ¡Es el caso de uso 3!
 
El problema original garantiza que $Q, P, A$ no son colineales, que $Q, P, B$ tampoco, y que la pared no contiene a $Q$ ni a $P$. Gracias a eso, basta con revisar signos opuestos.
 
Probemos con $A(3, 0)$, $B(3, 3)$, $Q(2, 2)$ y $P(4, 2)$:
 
| Pregunta | Cálculo | Resultado |
|---|---|:---:|
| ¿Dónde está $A$ respecto a $QP$? | $orientacion(Q, P, A)$ | $-4$ |
| ¿Dónde está $B$ respecto a $QP$? | $orientacion(Q, P, B)$ | $+2$ |
| ¿Dónde está $Q$ respecto a la pared? | $orientacion(A, B, Q)$ | $+3$ |
| ¿Dónde está $P$ respecto a la pared? | $orientacion(A, B, P)$ | $-3$ |
 
Las dos parejas tienen signos opuestos, así que los segmentos se cruzan: **la pared tapa la luz**.
 
Lo mejor es que funciona igual si la pared es vertical, horizontal o inclinada, y sin un solo decimal.
 
---
## 📏 Restricciones
 ¿Qué tan grandes pueden ser las coordenadas sin que el resultado se salga del tipo de dato?
 
Llamemos $M$ al **valor más grande que puede tener una coordenada**, sin importar el signo. Por ejemplo, si el enunciado dice $-1000 \le x, y \le 1000$, entonces $M = 1000$.
 
En el peor caso:
 
1. Al restar dos puntos, una componente puede llegar a $M - (-M) = 2M$.
2. Cada multiplicación del producto cruz puede llegar a $2M \cdot 2M = 4M^2$.
3. Al restar las dos multiplicaciones, el resultado puede llegar a $8M^2$.
Ese $8M^2$ es lo que debe caber en la variable:
 
| Tipo de dato | Es seguro si las coordenadas llegan hasta |
|---|---|
| `int` | $M = 16\,383$ |
| `long long` | $M = 10^9$ |
| Más grandes | usa `__int128` (si el compilador lo permite) |
 
- Con coordenadas **enteras**, el resultado es exacto.
- Con coordenadas **decimales** hay error de precisión: compara contra una tolerancia $\varepsilon$ en lugar de usar $= 0$.
- Esta versión de un solo número es para **geometría $2D$**. En $3D$ el resultado es un vector completo.
---
 
## ⚠️ Errores comunes
 
| Error | Cómo evitarlo |
|---|---|
| Invertir el orden de los vectores | $cruz(A, B) = -cruz(B, A)$: define un orden y respétalo |
| Usar puntos como si fueran vectores desde ellos | Primero resta el punto de partida: $B - A$ y $P - A$ |
| Desbordamiento | Usa el tipo grande **antes** de multiplicar, no después |
| Multiplicar dos orientaciones para comparar signos | El producto puede desbordarse: compara los signos por separado |
| Olvidar el caso $0$ | Piensa siempre qué pasa si los puntos son colineales |
| Olvidar el $\frac{1}{2}$ o el valor absoluto en un área | Si divides en enteros, además perderás el $.5$ |
 
---
 
## 📚 Referencias
 
- Stewart, K. (2026, 21 de octubre). Cross product. Encyclopædia Britannica. [LINK](https://www.britannica.com/science/cross-product)
- Castrillón Calderón, W. E. Ejercicio A: Alumbrado. Maratón de Programación, Universidad de la Amazonia. [LINK](https://github.com/Jaiderbr/UA-problems/blob/main/Alumbrado/alumbrado.pdf)
- cp-algorithms. Oriented area of a triangle. [LINK](https://cp-algorithms.com/geometry/oriented-triangle-area.html)
---
 
## 💻 Código
 
*(pendiente por el momento)*
 
## 🔍 Explicación del código
 
*(pendiente — se completa junto con el código)*
 
---
 
## 🏆 Retos

 