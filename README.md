# computational-mathematics

This repository is dedicated to the homework for the Computational Mathematics MIPT course.

### Решение нелинейный уравнений и нелинейных систем уравнений

**Половинное деление.** $f(a)f(b) < 0$, $c = \frac{a+b}{2}$, оставляем ту половину, где знак меняется. Скорость $|b-a|/2^k$.

**Метод простой итерации.** Уравнение приводится к виду $x = \varphi(x)$, $x_{k+1} = \varphi(x_k)$. Сходится, если $|\varphi'(x)| \le q < 1$ в окрестности корня; $|x_k - x^*| \le q^k |x_0 - x^*|$.

**Метод Ньютона.** $x_{k+1} = x_k - \dfrac{f(x_k)}{f'(x_k)}$, квадратичная сходимость при простом корне.

**Модифицированный метод Ньютона.** $x_{k+1} = x_k - \dfrac{f(x_k)}{f'(x_0)}$ — производная считается один раз, сходимость линейная.

**Метод хорд (секущих).** $x_{k+1} = x_k - f(x_k)\dfrac{x_k - x_{k-1}}{f(x_k) - f(x_{k-1})}$, порядок $\frac{1+\sqrt5}{2}$.

**Вариационный метод: наискорейший спуск**

Решение системы \(\mathbf{F}(\mathbf{x})=\mathbf{0}\) сводится к
минимизации функционала
\[
\Phi(\mathbf{x}) = \tfrac12\|\mathbf{F}(\mathbf{x})\|^2
= \tfrac12\,\mathbf{F}^T\mathbf{F},
\qquad
\nabla\Phi = J^T(\mathbf{x})\,\mathbf{F}(\mathbf{x}).
\]
Решение системы — точка глобального минимума \(\Phi=0\).

Градиентный спуск:
\[
\mathbf{x}^{k+1} = \mathbf{x}^k - \alpha_k\,\mathbf{g}^k,
\qquad
\mathbf{g}^k = J^T(\mathbf{x}^k)\mathbf{F}(\mathbf{x}^k).
\]
Шаг \(\alpha_k\) выбирается из минимизации линеаризованного
функционала \(\tfrac12\|\mathbf{F}-\alpha J\mathbf{g}\|^2\) по
\(\alpha\):
\[
\alpha_k = \frac{\mathbf{g}^T\mathbf{g}}{(J\mathbf{g})^T(J\mathbf{g})}
= \frac{\|\mathbf{g}\|^2}{\|J\mathbf{g}\|^2}.
\]
