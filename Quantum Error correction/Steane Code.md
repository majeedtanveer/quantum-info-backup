The Steane Code is a $[[7,1,1]]$ complete code. This means that this encodes one logical qubit in seven physical qubits. The qubits are represented by the dots at the vertices, and the logical operators $X_L$ and $Z_L$ can be chosen transversally, i.e. acting bitwise with physical $X$ and $Z$ on all 7 qubits. The [[Quantum Error Correction#Stabilizer formalism|stabilizer operators]] which allow to detect both phase and bit flip errors, correspond to 4-qubit $X$- or $Z$-type operators $S_X^{(i)}$ and $S_Z^{(i)}$, each acting on the 4 physical qubits belonging to 3 plaquettes. The code can correct up to one  arbitrary fault on any of the seven physical data qubits.

![[Pasted image 20250826105343.jpg]]

## Logical operators

$X_L=X_1X_2X_3X_4X_5X_6X_7$
$Z_L=Z_1Z_2Z_3Z_4Z_5Z_6Z_7$

The minimum weight ([[distance]]) is three, because the edges of the triangle can also be represent logical operators:

Example:
$X_L=X_1X_2X_3$

The logical [[Hadamard-Gate|Hadamard]] (not necessarily hermitian!) can be defined as $H_LX_LH_L^\dagger=Z_L$. This stay in the stabilizer group per definition. This is similar to the logical [[Phase-Gate]] $S_LZ_LS_L^\dagger=Z_L$ and all other operators in the [[Clifford Gates|Clifford Group]]. The [[T-Gate]] can not be implemented on the Steane code because it is not in the Clifford Group.


## Logical qubits

By applying the [[Kitaev's toric code#Number of encoded logical qubits and logical operators|projectors]] to the state $|0\rangle^{\otimes N}$ we get the analytical expression for $|0_L\rangle$:
$$
\begin{align*}
\prod_i^{N} \frac{\mathbb{I}+S_i}{2} = \frac{1}{\sqrt{8}}(&|0000000\rangle + |1010101\rangle+|0110011\rangle+|0001111\rangle \\
+&|1100110\rangle+|1011010\rangle+|0111100\rangle+|1101001\rangle)
\end{align*}
$$
## Lookup table

Do determine the lookup table for $X$ errors one needs to look for the $i$-th qubit for error $X_i$ and what syndromes have $Z_i$. For $Z$-errors this is analogous. $Y$-Errors can be fixed by combining both tables because $Y_i=X_iZ_i$.

|             |  Syndrome   |             |  Correction  |
| :---------: | :---------: | :---------: | :----------: |
| $S_Z^{(1)}$ | $S_Z^{(2)}$ | $S_Z^{(3)}$ |              |
|      +      |      +      |      +      | $\mathbb{I}$ |
|      +      |      +      |      -      |    $X_2$     |
|      +      |      -      |      +      |    $X_4$     |
|      +      |      -      |      -      |    $X_6$     |
|      -      |      +      |      +      |    $X_1$     |
|      -      |      +      |      -      |    $X_3$     |
|      -      |      -      |      +      |    $X_5$     |
|      -      |      -      |      -      |    $X_7$     |
## Failure probability
The [[Quantum Error Correction#Improvements|failure probability]] is $p_\text{fail}=\binom{7}{2}p^{2}\cdot(1-p)^{5}+O(p^{3})$



