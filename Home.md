Welcome to the tec-travel-sales-man wiki!


## Shor's Algorithm 
is a quantum algorithm, discovered by mathematician Peter Shor in 1994, that efficiently solves the problem of integer factorization. This means it can find the prime factors of a large integer much faster than the best-known classical algorithms. The significance of Shor's Algorithm is profound because it can break widely used forms of public-key cryptography, such as RSA, which rely on the difficulty of factorization as a security mechanism.

Here’s a simplified explanation of how Shor's Algorithm works:

### 1. Problem Formulation
The goal is to find the prime factors of a large number \(N\). Shor's Algorithm achieves this by finding the period \(r\) of a function related to \(N\), which is a crucial step for factorization.

### 2. Quantum Part: Period Finding
The core of Shor's Algorithm is quantum period finding. This is where quantum computing shines, offering exponential speedup over classical methods. The steps are:

- **Quantum Superposition**: Prepare a quantum state in a superposition of all possible inputs. This uses the principle of quantum parallelism, allowing the algorithm to effectively evaluate the function at many points simultaneously.
- **Function Evaluation**: A function \(f(x) = a^x \mod N\) is evaluated in a quantum system, where \(a\) is a randomly chosen number less than \(N\) that is co-prime to \(N\). The function is periodic, and the goal is to find the period \(r\), which is the smallest positive integer such that \(f(x + r) = f(x)\).
- **Quantum Fourier Transform (QFT)**: Apply the Quantum Fourier Transform to the state resulting from the function evaluation. QFT is used to find the frequency of a waveform, and in this context, it helps in extracting the period \(r\) from the superposition of states.
- **Measurement and Classical Post-Processing**: After applying QFT, measuring the quantum state collapses it to a value correlated with the period \(r\). Classical algorithms are then used to extract \(r\) from this measurement.

### 3. Classical Part: Using the Period to Find Factors
Once the period \(r\) is known, there are a few classical steps to actually find a factor of \(N\):

- **Check if \(r\) is even and \(a^{r/2} \not\equiv -1 \mod N\)**: These conditions need to be satisfied to proceed. If \(r\) is odd or \(a^{r/2} \equiv -1 \mod N\), a different \(a\) is chosen, and the quantum part is repeated.
- **Compute the Greatest Common Divisor (GCD)**: Calculate the GCD of \(N\) and both \(a^{r/2} + 1\) and \(a^{r/2} - 1\). This step often yields a non-trivial factor of \(N\).

### Efficiency and Impact
Shor's Algorithm is exponentially faster than the best classical algorithms for large integers. While quantum computers that can run Shor's Algorithm for practically significant integer sizes do not yet exist, the development of such quantum computers could compromise current cryptographic systems. This potential has spurred interest in quantum-resistant cryptography, which seeks to develop new cryptographic systems that can remain secure even in the face of quantum computing capabilities.

In summary, Shor's Algorithm is a groundbreaking quantum algorithm that demonstrates the potential of quantum computing to solve certain problems much more efficiently than is possible with classical computing. Its discovery has significant implications for cryptography and computational number theory.