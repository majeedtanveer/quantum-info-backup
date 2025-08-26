## Concepts of Quantum Fault-Tolerance
Problem: Errors can occur anywhere in a quantum circuit (not only after encoding).
Example: 3-qubit code with $X$-error during the encoding:

![[Pasted image 20250826141239.png]]

$\Rightarrow$ Subsequent stabilizer measurement leads to syndrome $Z_1Z_2=-1$, $Z_2Z_3=-1$ and the conclusion is that an $X_2$-error has happened on the code. Correction attempt $X_2$ yields $\alpha|111\rangle + \beta|000\rangle$, i.e. a logical bit flip error $X_L$
$\Rightarrow$ Example of a single uncorrectable (bit flip error).

Underlying reason: **uncontrolled error propagation**

Using $\mathrm{C}_1\mathrm{NOT}_2=\frac{1}{2}(\mathbb{I}+Z_1) \otimes \mathbb{I} + \frac{1}{2}(\mathbb{I}-Z_1) \otimes X_2$

