# Extremal Generator Rigidity for Boolean Difference Graphs

**AIMath Project** · Research direction and oversight: **なしみるく**  
Research short note · AI-assisted · No external peer review

## Abstract

Let the edges of a Boolean cube be all pairs whose difference is one of $r$ linearly independent integer moves up to sign. The known diameter bound $2^r-1$ is attained by the binary carry path. We classify every generator system attaining this bound: after projection onto $r$ coordinate representatives, it is a binary carry system up to coordinate permutations, bit reflections and individual move signs. Additional coordinates are constants, copies or complements of the representative coordinates. On exactly $r$ fixed labeled coordinates, identifying only move order and each move with its negative, the number of attaining systems is $2^{r-1}r!$. The proof is uniform in $r$ and does not rely on finite checks.

## Statement and conventions

Let $n\ge r\ge 1$, let $u_1,\ldots,u_r\in\mathbb Z^n$ be linearly independent over $\mathbb Q$, and let $G(U)$ be the simple graph whose vertex set is $\{0,1\}^n$, with an edge $xy$ exactly when

$$
y-x\in\{\pm u_1,\ldots,\pm u_r\}.
$$

For $j=1,\ldots,r$, define the carry vectors in $\mathbb Z^r$ by

$$
c_j=e_j-\sum_{i<j}e_i.
\qquad (1)
$$

Here coordinate 1 is the least significant coordinate. Reversing the coordinate order gives the equivalent convention $(0^{r-j},1,(-1)^{j-1})$.

**Extremal Rigidity Theorem.** Suppose a connected component $C$ of $G(U)$ has diameter $2^r-1$. There is a set $I$ of $r$ ambient coordinates such that coordinate projection $\pi_I$ restricts to an affine bijection

$$
\pi_I\colon C\longrightarrow\{0,1\}^r.
$$

Under projection each move maps to its corresponding projected move, and adjacency is preserved and reflected. After a permutation of the projected coordinates, complements of some projected bits, a permutation of the moves, and replacement of individual moves by their negatives, the projected moves are precisely $c_1,\ldots,c_r$.

Every remaining ambient coordinate on $C$, expressed as a function of the projected coordinates before or after these operations, is one of

$$
0,\qquad1,\qquad x_i,\qquad1-x_i.
\qquad (2)
$$

Thus the extremal component and its full generator system are obtained from the binary carry construction by signed coordinate symmetries and by adding constant coordinates or repeated coordinates, with optional complementation of each repeated coordinate.

Conversely, extend the reduced carry moves by the linear part of any such affine coordinate lift, retaining at least one representative of each reduced coordinate. The image of that lift is a full connected component and has diameter $2^r-1$. In particular, the generator systems attaining this diameter on a fixed labeled coordinate set of size $r$, identifying move order and the sign of each individual move, number exactly

$$
N_r=2^{r-1}r!.
\qquad (3)
$$

In (3), coordinate permutations and bit complements act on the systems being counted. If they too are identified, the theorem gives one equivalence class. The count concerns reduced systems on exactly $r$ labeled coordinates. Arbitrary ambient duplications and constants are described by (2) rather than included in $N_r$.

## 1. Extremality gives a full affine cube and a path

Fix a vertex $b\in C$ and put $W=\operatorname{span}_{\mathbb R}\{u_1,\ldots,u_r\}$. Integer vectors independent over $\mathbb Q$ are independent over $\mathbb R$, since their matrix has rank $r$ over both fields. Every vertex of $C$ lies in $b+W$.

Choose $r$ rows of the $n\times r$ move matrix with a nonsingular $r\times r$ minor, and let $I$ be the corresponding coordinates. The linear map $\pi_I|_W$ is an isomorphism. Consequently $\pi_I$ is injective on $b+W$. Since $\pi_I(C)\subseteq\{0,1\}^r$,

$$
|C|\le2^r.
\qquad (4)
$$

A finite connected graph has diameter at most one less than its number of vertices. The assumed diameter and (4) force $|C|=2^r$, so $\pi_I(C)=\{0,1\}^r$.

Take a shortest path between two vertices at distance $2^r-1$. It visits all $2^r$ vertices of $C$. An additional edge between nonconsecutive vertices of this path would shorten the route between its endpoints. Therefore the entire component is the path $P_{2^r}$.

All $r$ moves occur on its edges. To see this, differences of vertices of $C$ span an $r$-dimensional space, since their projected images form the full cube. Path edge differences span all these differences. A proper subset of the $r$ independent moves spans dimension at most $r-1$, which cannot suffice. Each occurring move is a difference of two Boolean vertices, so every entry of every $u_j$ belongs to $\{-1,0,1\}$.

The same cardinality argument also proves

$$
C=(b+W)\cap\{0,1\}^n.
\qquad (5)
$$

Indeed, the right side injects into a set of size $2^r$ and already contains $C$.

Put $v_j=\pi_I(u_j)$. These vectors are linearly independent and nonzero. For $x,y\in C$, an edge labeled $j$ projects to a difference $\pm v_j$. Conversely, if $\pi_I(y)-\pi_I(x)=\pm v_j$, then

$$
\pi_I(y-x\mp u_j)=0.
$$

The vector in parentheses lies in $W$, where $\pi_I$ is injective. Hence $y-x=\pm u_j$. The projection therefore preserves and reflects every edge, and the graph on the full projected cube generated by $v_1,\ldots,v_r$ is exactly $P_{2^r}$.

It remains to classify these reduced generator systems.

## 2. The support sizes are exactly $1,\ldots,r$

Let $v\in\{-1,0,1\}^r\setminus\{0\}$, and let $s=|\operatorname{supp}(v)|$. To form an oriented edge $x\longrightarrow x+v$ in the cube, every coordinate in its support fixes the start bit uniquely. Coordinates outside the support are arbitrary. Thus the number of undirected edges with difference $\pm v$ is

$$
2^{r-s}.
\qquad (6)
$$

Each unordered edge has exactly one of these orientations. Distinct independent moves never generate the same edge, since that would make them equal up to sign. A path on $2^r$ vertices has $2^r-1$ edges. If $s_j=|\operatorname{supp}(v_j)|$, then

$$
\sum_{j=1}^r2^{r-s_j}=2^r-1.
\qquad (7)
$$

Here (7) writes the integer with binary expansion $11\cdots1$, of length $r$, as a sum of exactly $r$ powers of two. Repeatedly replace two equal summands $2^a+2^a$ by $2^{a+1}$. Each replacement decreases the number of summands by one. The terminal expression is the unique binary expansion of the integer and has $r$ summands. The initial expression already had $r$ summands, so no replacement is possible. Its exponents are therefore precisely $0,1,\ldots,r-1$. It follows that

$$
\{s_1,\ldots,s_r\}=\{1,\ldots,r\}.
\qquad (8)
$$

Relabel the moves in increasing order of support size, so that $s_j=j$.

## 3. Contracting the unique size-one move

We prove the reduced classification by induction on $r$. For $r=1$, the sole move is $\pm e_1$, as required.

Assume $r\ge2$. By (8), the unique size-one move is $\pm e_a$ for some coordinate $a$. Choose its sign to be $e_a$. Its edges form the perfect matching

$$
M=\{\{(0,z),(1,z)\}\colon z\in\{0,1\}^{r-1}\},
\qquad (9)
$$

where the first displayed bit is coordinate $a$.

A path on an even number of vertices has a unique perfect matching. Its first endpoint forces its incident edge into the matching. Removing the first two vertices proves the assertion recursively. Thus the matching edges in the path order alternate with the other edges. Contracting all edges of $M$ gives the path $P_{2^{r-1}}$.

Every other move contains coordinate $a$ in its support. Suppose some other move $v$ had $v_a=0$. Choose any legal edge $z\longrightarrow z+\bar v$ in the cube with coordinate $a$ omitted. Such an edge exists because $\bar v\in\{-1,0,1\}^{r-1}\setminus\{0\}$. The four distinct vertices

$$
(0,z),\quad(1,z),\quad(1,z+\bar v),\quad(0,z+\bar v)
$$

would form a cycle using $e_a$ and $v$, contrary to the path structure. Consequently $(v_j)_a\in\{-1,1\}$ for every $j\ge2$.

Let $w_j$ be $v_j$ with coordinate $a$ deleted, for $j=2,\ldots,r$. These $r-1$ moves are linearly independent. A relation among them would lift to

$$
\sum_{j=2}^r\lambda_jv_j=t e_a,
$$

and independence of $e_a,v_2,\ldots,v_r$ forces every coefficient to vanish.

The contracted graph is exactly the Boolean graph generated by $w_2,\ldots,w_r$. Projection of a nonmatching edge gives a legal edge of that graph. Conversely, for any oriented legal edge $z\longrightarrow z+w_j$, the bit in coordinate $a$ is uniquely determined by $(v_j)_a$, so the edge lifts to a legal edge between the two matching pairs. All vertices of the full cube are available. This proves both edge preservation and reflection after contraction. Independence also excludes coinciding projected move directions, so the quotient has no parallel edge ambiguity.

The induction hypothesis now applies to this full $(r-1)$-cube path.

## 4. Alternation forces all remaining signs

Apply the coordinate permutation, bit complements, and individual move signs supplied by induction in the coordinates other than $a$. These are genuine cube symmetries and generator sign choices in the original graph. We may therefore assume that, for an ordering $a_2,\ldots,a_r$ of the remaining coordinates,

$$
w_j=e_{a_j}-\sum_{2\le i<j}e_{a_i},\qquad j=2,\ldots,r.
\qquad (10)
$$

Write the full vectors as

$$
v_j=t_j e_a+w_j,\qquad t_j\in\{-1,1\}.
\qquad (11)
$$

In ordinary binary order, the quotient cube vertices $z_0,\ldots,z_{2^{r-1}-1}$ form its path, and every oriented edge $z_{k-1}\longrightarrow z_k$ has difference $+w_j$ for its label $j$. This follows directly from binary increment. Alternatively, the binary-value functional takes the value 1 on each vector in (10), proving the same orientation statement and excluding extra edges.

If an edge has label $j$, its unique lift starts at bit $(1-t_j)/2$ and ends at bit $(1+t_j)/2$ in coordinate $a$. Consider two consecutive quotient edges, of labels $j$ and $\ell$. At their shared matching pair, their two incident lifted edges must attach to different vertices. Attaching to the same vertex would give degree 3 after including the matching edge. Therefore

$$
\frac{1+t_j}{2}\ne\frac{1-t_\ell}{2},
$$

which, for signs in $\{-1,1\}$, is equivalent to $t_j=t_\ell$.

It follows successively along the quotient path that the sign attached to every edge is the same. Each quotient generator occurs on an edge, so

$$
t_2=\cdots=t_r=t.
\qquad (12)
$$

When the quotient has only one edge, (12) holds with its single sign and needs no internal vertex argument. Complement coordinate $a$ if necessary to make $t=-1$, and rechoose the irrelevant sign of the size-one move. Equations (10)--(12) give

$$
v_1=e_a,\qquad
v_j=e_{a_j}-e_a-\sum_{2\le i<j}e_{a_i}\quad(j\ge2).
$$

With $a_1=a$, these are exactly the carry vectors (1). The induction is complete.

The proof also shows that the supports are a strictly nested chain. This conclusion was derived through contraction, rather than assumed from their distinct sizes.

## 5. The ambient coordinates

The inverse of $\pi_I$ on $b+W$ is affine. Each ambient coordinate therefore becomes a real affine function

$$
f(x)=\beta+\sum_{i=1}^r\alpha_i x_i
$$

which takes only values 0 and 1 on the full cube.

If $f(0)=0$, every $\alpha_i=f(e_i)$ is 0 or 1. At most one coefficient is 1, since evaluating at the all-ones vector must still give a value at most 1. Thus $f=0$ or $f=x_i$.

If $f(0)=1$, every $\alpha_i=f(e_i)-1$ is 0 or $-1$. At most one coefficient is $-1$, since the value at the all-ones vector is nonnegative. Thus $f=1$ or $f=1-x_i$. This proves (2).

Every move occurs on an edge of $C$, so these functions also determine its entries in every redundant ambient coordinate. A constant coordinate contributes 0 to all moves. A duplicate of coordinate $i$ repeats row $i$ of the projected move matrix, and a complemented duplicate repeats its negative. Hence the classification describes the given full generator system as well as the component vertices.

For the converse, embed the full reduced cube by any collection of the coordinate functions in (2), retaining at least one representative of each reduced coordinate. Extend the carry moves by the corresponding coordinate differences. The retained representatives preserve independence and reflect all edges on the embedded cube. A legal move from a vertex in the image stays in the same affine subspace, and every Boolean vertex of that affine subspace belongs to the image. Thus the image is a full component. Binary increment gives the path $P_{2^r}$, so its diameter is $2^r-1$.

## 6. Exact count on labeled reduced coordinates

Fix the coordinate labels $1,\ldots,r$. Since there is one move of every support size, an unordered generator system determines its support chain unambiguously. Such a chain is equivalent to an ordering $a_1,\ldots,a_r$ of the coordinates, giving $r!$ choices.

For a fixed chain, choose the sign of each move so that its coefficient on its newly appearing coordinate $a_j$ is $+1$. Every signed-coordinate image of the carry system then has the form

$$
v_1=e_{a_1},\qquad
v_j=e_{a_j}-\sum_{i<j}\epsilon_i\epsilon_j e_{a_i},
\quad \epsilon_i\in\{-1,1\}.
\qquad (13)
$$

Indeed, apply the diagonal coordinate sign matrix with diagonal entries $\epsilon_i$ to the standard carry vectors, and orient the $j$-th resulting move by multiplication by $\epsilon_j$. The classification proves that (13) exhausts all systems for this support chain.

The simultaneous change $\epsilon_i\mapsto-\epsilon_i$ leaves (13) unchanged. These are the only duplications. For every $j\ge2$, the coefficient on $a_1$ in $v_j$ recovers $-\epsilon_1\epsilon_j$, so equality of systems recovers all $\epsilon_j$ relative to $\epsilon_1$. There are therefore exactly $2^{r-1}$ systems for each chain. Distinct chains give distinct systems because their supports differ. Multiplying by $r!$ proves (3), including $N_1=1$.

## Relation to prior work

The note's scope is the inverse classification of the **specified integer generator systems** at equality and the resulting fixed-label count. It is not a claim to the binary path, its diameter, the ambient affine-cube description in isolation, or any historical priority.

- Klavžar and Milutinović [1, §2] define the Sierpiński graph whose binary specialization already has exactly the carry adjacencies. Hinz, Klavžar and Zemljič [2, §0.1 and Proposition 2.12] explicitly describe the binary numerical order and diameter. Their discussion of the Chinese rings graph concerns a Gray-code relabeling, not a classification of integer move systems.
- The upper bound by coordinate projection and the full-size affine-cube geometry are part of the theory of hypercube sections. Melo and Winter [3, §§1, 3, proof of Theorem 3.1] state the upper bound and give the maximum-size case through disjoint supports. Reflecting about a Boolean base point reduces the affine setting to that linear one. For further results on section sizes see Groenland and Johnston [5].
- Windisch [4, Definition 2.1 and Proposition 2.3] treats the general lattice-polytope difference-graph model. Realizing a path in that broader model does not classify the $r$ independent directions of a graph on a Boolean cube.

The bounded literature review did not identify a statement equivalent to the inverse classification and the labeled enumeration together. It was not exhaustive and does not establish priority.

## Proof verification and attribution

The proof is included in full. In an internal AI-assisted audit, a reviewer fixed a general derivation before consulting the writer's proof, but had been given the same statement and a nine-step outline. A second ordinary ChatGPT session received the statement, conventions and selected public references, but no writer proof or earlier verdict; it also derived the classification, the converse and the count. For the second session, the isolation settings and what was supplied are documented by the dispatcher, not independently attested. These are checks of the argument rather than independent discovery, external peer review or machine-checked formalization.

AIMath Project is the citation name. なしみるく directed and oversaw the research. AI tools assisted proof development, verification and writing.

## References

1. Sandi Klavžar and Uroš Milutinović, “[Graphs $S(n,k)$ and a Variant of the Tower of Hanoi Problem](https://dml.cz/handle/10338.dmlcz/127341),” *Czechoslovak Mathematical Journal* **47** (1997), 95–104, especially §2. [Publisher archive PDF](https://www.dml.cz/bitstream/handle/10338.dmlcz/127341/CzechMathJ_47-1997-1_7.pdf).
2. Andreas M. Hinz, Sandi Klavžar and Sara Sabrina Zemljič, “[A survey and classification of Sierpiński-type graphs](https://doi.org/10.1016/j.dam.2016.09.024),” *Discrete Applied Mathematics* **217** (2017), 565–600. [Author version, 6 September 2016](https://users.fmf.uni-lj.si/klavzar/preprints/Ssurveyrevised.pdf), §0.1 and Proposition 2.12.
3. Nolmar Melo and Andreas Winter, “[Intersection patterns of linear subspaces with the hypercube](https://arxiv.org/html/1712.01763v2),” arXiv:1712.01763v2, §3.
4. Tobias Windisch, “[The fiber dimension of a graph](https://arxiv.org/abs/1601.04527v1),” arXiv:1601.04527v1, §2.
5. Carla Groenland and Tom Johnston, “[Intersection sizes of linear subspaces with the hypercube](https://arxiv.org/abs/1810.02729v1),” arXiv:1810.02729v1.
