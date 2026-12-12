Below is a **concise, exam-oriented table** covering all essential indefinite/definite integrals for your *International Advanced Calculus (A) 2* course, sorted by category for easy lookup. All results are fully aligned with the syllabus requirements:

---
# 📋 Master Table of Essential Integrals
| Category | Indefinite Integral Formula | Corresponding Common Definite Integral (with verified result) | Notes |
| :--- | :--- | :--- | :--- |
| --- | 🟢 Basic Power & Reciprocal Functions | --- | --- |
| 1 | $\int k\ dx = kx + C$ (k = constant) | $\int_a^b k\ dx = k(b-a)$ | The integral of a constant is just constant times interval length |
| 2 | $\int x^n dx = \frac{x^{n+1}}{n+1} + C \quad (n\neq -1)$ | $\int_0^1 x^n dx = \frac{1}{n+1} \quad (n>-1)$ | Fails when $n=-1$, which is the next rule |
| 3 | $\int \frac{1}{x} dx = \ln|x| + C$ | $\int_1^e \frac{1}{x} dx = 1$ | Absolute value ensures validity for negative $x$ |
| --- | 🟢 Exponential & Logarithmic Functions | --- | --- |
| 4 | $\int e^x dx = e^x + C$ | $\int_0^1 e^x dx = e-1$ | The only function equal to its own antiderivative |
| 5 | $\int a^x dx = \frac{a^x}{\ln a} + C \quad (a>0, a\neq1)$ | $\int_0^2 2^x dx = \frac{3}{\ln2}$ | Generalization of the $e^x$ rule |
| 6 | $\int \ln x dx = x\ln x - x + C$ | $\int_1^e \ln x dx = 1$ | Solved by integration by parts, treat hidden $1$ as $dv$ |
| --- | 🟢 Basic Trigonometric Functions | --- | --- |
| 7 | $\int \sin x dx = -\cos x + C$ | $\int_0^\pi \sin x dx = 2$ | The classic symmetric positive area under sine curve |
| 8 | $\int \cos x dx = \sin x + C$ | $\int_0^{\pi/2} \cos x dx = 1$ | |
| 9 | $\int \sec^2x dx = \tan x + C$ | $\int_0^{\pi/4} \sec^2x dx =1$ | Derivative of tangent in reverse |
| 10 | $\int \csc^2x dx = -\cot x + C$ | $\int_{\pi/4}^{\pi/2} \csc^2x dx =1$ | |
| 11 | $\int \sec x \tan x dx = \sec x + C$ | $\int_0^{\pi/4} \sec x \tan x dx = \sqrt{2}-1$ | |
| 12 | $\int \csc x \cot x dx = -\csc x + C$ | $\int_{\pi/4}^{\pi/2} \csc x \cot x dx = \sqrt{2}-1$ | |
| 13 | $\int \tan x dx = -\ln|\cos x| + C$ | $\int_0^{\pi/4} \tan x dx = \frac{1}{2}\ln2$ | Derived via u-substitution |
| 14 | $\int \cot x dx = \ln|\sin x| + C$ | $\int_{\pi/4}^{\pi/2} \cot x dx = \frac{1}{2}\ln2$ | |
| 15 | $\int \sec x dx = \ln|\sec x + \tan x| + C$ | $\int_0^{\pi/4} \sec x dx = \ln(1+\sqrt{2})$ | |
| 16 | $\int \csc x dx = \ln|\csc x - \cot x| + C$ | $\int_{\pi/4}^{\pi/2} \csc x dx = \ln(1+\sqrt{2})$ | |
| --- | 🟢 Inverse Trigonometric Functions | --- | --- |
| 17 | $\int \frac{1}{a^2+x^2} dx = \frac{1}{a}\arctan\left(\frac{x}{a}\right) + C$ | $\int_0^a \frac{1}{a^2+x^2} dx = \frac{\pi}{4a}$ | The standard arctangent integral |
| 18 | $\int \frac{1}{\sqrt{a^2-x^2}} dx = \arcsin\left(\frac{x}{a}\right) + C \quad (a>0)$ | $\int_0^a \frac{1}{\sqrt{a^2-x^2}} dx = \frac{\pi a}{2}$ | Definite integral result is exactly 1/4 of a unit circle area |
| 19 | $\int \arcsin x dx = x\arcsin x + \sqrt{1-x^2} + C$ | $\int_0^1 \arcsin x dx = \frac{\pi}{2} -1$ | Solved by integration by parts |
| 20 | $\int \arctan x dx = x\arctan x - \frac{1}{2}\ln(1+x^2) + C$ | $\int_0^1 \arctan x dx = \frac{\pi}{4} - \frac{1}{2}\ln2$ | |
| --- | 🟢 Special Common Definite Integrals (Exam Hotspots) | --- | --- |
| 21 | — | Wallis' Formula (for even/odd powers of sin/cos over $[0,\pi/2]$):<br>$\int_0^{\pi/2}\sin^n x dx = \int_0^{\pi/2}\cos^n x dx = $<br>$\begin{cases} \frac{(n-1)!!}{n!!} \cdot \frac{\pi}{2} & n\text{ is even} \\ \frac{(n-1)!!}{n!!} & n\text{ is odd} \end{cases}$ | Saves you huge time on high-power trig integrals, no need for repeated integration by parts |
| 22 | — | $\int_{-a}^a f(x) dx = \begin{cases} 2\int_0^a f(x)dx & f(x) \text{ is even function} \\ 0 & f(x) \text{ is odd function} \end{cases}$ | Symmetry trick, instantly eliminates odd function integrals over symmetric intervals |

---
### Quick Reminder
All indefinite integrals **must add the arbitrary constant $C$** — this is the most common point of deduction in quizzes/exams. The definite integral results listed above are the most frequently tested standard cases in your international advanced calculus course, you can directly use them as shortcuts without re-derivation.