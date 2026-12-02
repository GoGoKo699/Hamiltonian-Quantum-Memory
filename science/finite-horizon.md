# Finite-time onset of quantum bath memory

The [static-bath example](examples.md#an-arbitrarily-weak-bath-term-changes-the-all-time-answer) has a qutrit port and a qubit bath with Hamiltonian

```math
H_g=C\otimes Z+g I_3\otimes X,\qquad C=\mathrm{diag}(-1,0,1).
```

The longitudinal coupling sets the unit of time. Let $`\tau`$ be the known initial bath state, $`m=|\langle 0|\tau|1\rangle|`$ its coherence in the bath Z basis, and $`x=|g|T`$ the transverse angle allowed by the hard idle horizon T. Keep the [original simulator contract](model.md#permitted-simulators), including the physical reset, free classical records and the sealed reference. Write $`\epsilon_1(T;g,\tau)`$ for the optimum with classical persistent memory.

## The time law

There are universal $`T_0,g_0,c,C_0>0`$ such that for every $`T\ge T_0`$, $`|g|\le g_0`$ and every bath state,

```math
c\min\{1,x^2+mx\}
\ \le\ \epsilon_1(T;g,\tau)\
\le\ C_0\min\{1,x^2+mx\}.
```

For $`g\ne0`$ in the same weak-coupling range, a stronger large-time bound is

```math
\epsilon_1(T;g,\tau)
\ \ge\
1-2\exp\!\left(-\frac{\lfloor T/T_{\rm round}\rfloor}{32}\right),
\qquad
T_{\rm round}=\frac{5\pi}{2}+\frac{3\pi}{4|g|}.
```

The short-time power is quadratic for a Z-diagonal bath. At fixed nonzero initial coherence, it is linear as x tends to zero. The crossover occurs at x of order m. A constant distinction takes time of order $`1/|g|`$ as g tends to zero, uniformly in the initial state. These are order bounds for this family. The exponential inequality supplies an achievable approach to unit error and leaves the optimal deficit open.

## An upper bound for adaptive testers

Use the exact classical realization of $`H_0`$ for the same initial state. To expand the tester output, decompose $`\tau=\tau_{\rm d}+\tau_{\rm o}`$ into its Z-diagonal and off-diagonal parts. The trace norms of these operators are 1 and $`2m`$. For a fixed tester, conjugating the bath by Z sends g to −g and acts trivially on all laboratory operations. The reduced output is therefore even in g for input $`\tau_{\rm d}`$ and odd for $`\tau_{\rm o}`$. All settings of a tester chosen for a particular g are held fixed during this comparison.

To bound the expansion with adaptive waits, describe a finite tester as a classical outcome tree with branchwise idle paths of total duration at most T. Place each node at the accumulated idle time along its path. Partition the common time interval $`[0,T]`$ at these node times. At each node, apply its instrument on the corresponding history register, recording outcomes in distinct new history sectors. Branches that have finished carry their output forward without further evolution. Isometries and ancillary resets can be included by taking a joint register with the needed empty slots. All the interposed joint maps on bath, laboratory and history are trace preserving and completely positive. Instruments with general outcome spaces have the same clock description with classical records and branch-dependent scheduled maps, or follow by finite outcome and duration approximation on the fixed finite experiment. A duration rounding may be made downward on each idle interval to preserve the hard bound, and joint propagators are uniformly continuous on $`[0,T]`$.

Between nodes the perturbation acts on the active histories as the commutator with $`I_3\otimes X`$. Its induced trace norm on Hermitian operators is at most 2, including the classical register and any laboratory reference. An inactive history has perturbation zero. The nth time-ordered insertion thus has trace norm at most $`(2|g|T)^n/n!`$ times the trace norm of its input operator. The estimate uses only the time bound, with no factor counting interventions. One can obtain it by expanding each fixed interval and combining all ordered integration domains, using contractivity across the unperturbed maps and at the final bath trace.

In the diagonal part only orders at least two can contribute to the difference. In the off-diagonal part the zeroth-order output vanishes and orders at least one suffice. Taking half the trace norm gives

```math
\epsilon_1(T;g,\tau)
\ \le\
\min\!\left\{1,\ \tfrac12(e^{2x}-1-2x)+m(e^{2x}-1)\right\}.
```

This argument fixes one compatible classical simulator before the supremum over testers.

## A physical write, reset and read

Use the port levels with C eigenvalues 0 and 1 as a logical qubit P. Define the following laboratory operations.

- **Controlled phase.** Wait $`\pi/2`$ under the drift and apply the phase i to port level 1. At g=0 this gives $`D=|0\rangle\langle0|_P\otimes I+|1\rangle\langle1|_P\otimes Z`$. At nonzero g the actual operation uses exactly the same wait and port phase.
- **Bath rotation.** With the port parked in its zero-C level for an idle interval t, the bath rotates exactly by $`R(gt)=e^{-igtX}`$. When the port carries a logical state, swap that state into a trusted laboratory register during the wait and swap it back. That register never survives the storage reset.
- **Bath-controlled bit flip.** Conjugate D by Hadamards on P. In the ideal circuit this copies the bath Z basis value into a fresh port qubit.
- **Conditional bath rotation.** Use two controlled phases and two equal parked waits in the order whose operator product is $`D R(gt)D R(gt)`$. The ideal circuit rotates the bath by angle $`\psi=2gt`$ in port branch 0 and by zero in branch 1. This uses only positive idle intervals.

For the calculation call the circuit with ideal D and physical parked rotations the hybrid. Each occurrence of D in the physical circuit uses the full $`H_g`$ during its wait. The hybrid omits the transverse term only in those waits.

In the preparation version, first measure bath Z using a port prepared in the X-plus state, one controlled phase and an X-basis port measurement. Keep the observed bit j in the classical transcript. In the hybrid this puts the bath in $`|j\rangle`$ without rejecting any outcome. Rotate it through angle $`\theta`$ by a parked wait. A second version starts with the given bath state, skipping this preparation and setting $`\theta=0`$.

For either version, introduce a fresh Bell pair between the port and the sealed reference. Apply the controlled phase and measure the port in X. For outcome b, let $`|u_b\rangle=H|b\rangle`$ and $`|v_b\rangle=H|1-b\rangle`$ be reference basis vectors, where H denotes the one-qubit Hadamard here. A pure bath amplitude pair $`(\alpha,\beta)`$ gives the normalized hybrid reference–bath state

```math
\alpha |u_b\rangle_R|0\rangle_E+\beta |v_b\rangle_R|1\rangle_E.
```

The same encoding acts linearly on mixed bath inputs. The experiment erases the port and every other working quantum register at the storage cut. Only the classical outcomes and the inaccessible reference persist outside the bath. Then prepare the port in level 0, apply the bath-controlled bit flip, and apply the conditional bath rotation. In the hybrid, the two correlated output components occupy $`|u_b,0\rangle`$ and $`|v_b,1\rangle`$. Their remaining bath states have overlap $`-i\sin\psi`$ in the matrix element between those components.

Make a Bell measurement in that output basis, with its relative phase chosen from the calibrated couplings, the known initial state and the observed classical bits. With preparation, the sign of the off-diagonal element is set by j and the hybrid pass probability on every branch is

```math
\frac12+|\cos\theta\sin\theta\sin\psi|.
```

Without preparation it is $`1/2+m|\sin\psi|`$. Both scores average every preparation and write outcome. For an arbitrary classical-memory simulator, the terminal port is separable from the sealed reference conditional on accessible and hidden classical records. Even when the Bell projector depends on the accessible records, its success probability is at most $`1/2`$ on each such conditional state. This is the [one-round dimension lemma](memory_law.md#a-one-round-dimension-lemma) at $`D=1`$.

## Keeping the leading term under the full drift

The preparation version uses five controlled-phase waits and the version without preparation uses four. Write $`S`$ for their total duration in the chosen version. Both physical and hybrid circuits obey the bath Z symmetry used above. In their difference, each term in the time-ordered expansion has at least one insertion during the waits where the transverse terms differ. In degree n the volume of these ordered domains is bounded by

```math
\frac{T^n-(T-S)^n}{n!}\le\frac{ST^{n-1}}{(n-1)!}.
```

This holds for either tester because all durations are fixed independently of the observed outcomes. The diagonal part starts at degree two and the off-diagonal part at degree one. For either terminal pass event, summing the two estimates and using half the trace norm bounds the score difference by

```math
2e^{2x}\frac{S}{T}(x^2+mx).
```

In the small-phase range $`0\lt x\le1/2`$, use the preparation test if $`m\le x`$. Spend half of $`T-S`$ on each rotation, giving $`|\theta|=|\psi|=|g|(T-S)/2`$. Its advantage is bounded below by a fixed multiple of $`x^2`$ when $`T\ge 2S`$. If $`m>x`$, use the test without preparation and take $`|\psi|=|g|(T-S)`$. Its advantage is bounded below by a fixed multiple of mx. In either case, taking a sufficiently large universal $`T_0`$ makes the score difference smaller than half the ideal advantage. The resulting physical score beats the classical ceiling by order $`x^2+mx`$. For $`x>1/2`$, use monotonicity in T and the constant gap at $`T=1/(2|g|)`$, choosing $`g_0`$ small enough that this horizon is at least $`T_0`$. At g=0 the exact classical simulator gives zero error.

## A repeated witness at the inverse-coupling time

In the preparation version set $`|\theta|=\pi/4`$ and $`|\psi|=\pi/2`$. With the five strong waits, one round uses $`T_{\rm round}`$ as stated above. The hybrid pass probability is one for any bath state. Direct unitary perturbation over the strong waits bounds the physical loss by $`|g|S`$. For $`|g|\le 1/(4S)`$, physical success is therefore at least $`3/4`$ conditional on any preceding history. Each round uses a fresh reference and a new storage cut. The bath can retain its state from one round to the next.

An emulator with classical memory has conditional success at most $`1/2`$ in each round. Take the event that at least $`5/8`$ of N rounds pass, where $`N=\lfloor T/T_{\rm round}\rfloor`$. The one-sided Hoeffding bound for Bernoulli variables with bounded conditional success probabilities applies. Conditional exponential moments are bounded by those of a Bernoulli variable of mean $`3/4`$ for the lower tail and of mean $`1/2`$ for the upper tail, then iterated across rounds. Each error is at most $`\exp(-N/32)`$. The difference of event probabilities gives the stated result against every simulator permitted at horizon T. The bound is trivial when there is time for no complete round.

The clock charges all free evolution, including every rotated and controlled-phase wait. Port controls, resets and readouts retain the ideal instantaneous convention of the model. The experiment uses a fixed number of such operations per round and never drives or measures the bath directly. The proof concerns this calibrated drift and the dimension-one boundary. [Finite matrix checks](../verification/README.md#finite-horizon-witness) · [Earlier work](../references/related_work.md#elapsed-time-and-memory-witnesses)
