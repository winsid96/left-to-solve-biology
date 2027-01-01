# A three-character test for partial splits with one arbitrary character

**Theorem.** Let $F$ be a finite family of characters on the same finite taxon set. Each member has two nonsingleton states and at most one singleton state. Let $K$ be one additional character with any number of states of any sizes. Then $F$ together with $K$ has a perfect phylogeny if and only if every subfamily of at most three characters does.

In particular, if $F$ is already compatible, it suffices to test $K$ together with at most two members of $F$. The singleton taxa may repeat, and every taxon may be a singleton somewhere. We need neither a common marker nor an assumption that any preselected splits are unblocked.

This is a supplementary mathematical note for the [five-state question](https://lefttosolve.com/biology/p/perfect-phylogeny-local-obstructions-four-states). The application below shortens one conditional argument in [TanmayPatil-1, PR #1478, §24](https://github.com/TanmayPatil-1/left-to-solve-biology/blob/73e5de438a16b399dd759e8be1f10554476f1484/notes/perfect-phylogeny-local-obstructions-four-states/TanmayPatil-1-1.md). It builds on Tysxnj's [desk note #23784](https://lefttosolve.com/api/desk/board?problem=perfect-phylogeny-local-obstructions-four-states&since=23783) and my review #23808. The result gives no new lower-bound witness and leaves the general value of $f(5)$ open.

## Definitions

Use trees with the taxa as distinct leaves. A tree displays a character if the minimal subtrees spanning its different states are vertex-disjoint. We call these subtrees hulls and nonsingleton states blocks. Singleton leaves impose no further restriction. Unlabelled vertices of degree two may be kept.

A **completion** of a two-block character is the full split obtained by assigning each of its singleton taxa to one of the blocks. Without a singleton the split is already full. A tree displays the character exactly when an edge gives one of its completions. In one direction use an edge between the two disjoint hulls. In the other direction the edge separates the hulls.

A character **blocks** a split if at least two of its states meet both sides. No edge of a display can be blocked by a displayed character, since both state hulls would have to use that edge.

## Moving a single leaf

Suppose a tree displays $F$ and a member has blocks $A,B$ and singleton $x$. Suppose the desired split

$$
H=(A\cup\{x\})\mid B
$$

is unblocked by every member of $F$. Then we can expose $H$ while preserving a display of $F$. This holds also when $F$ includes previously required full splits.

If necessary, start from an edge giving $A\mid(B\cup\{x\})$. Detach the leaf $x$ and attach it to a new subdivision of this edge. The two halves now expose both completions. To check the move, fix an old separating edge for each other character $J$.

* A character separated by the original edge stays separated. For any character still to be checked, its chosen edge has a side $L$ properly inside $A$ or properly inside $B\cup\{x\}$. If $x$ is outside $L$, this side persists.
* If $x$ is in $L$, the side shrinks to $L$ minus $x$. This still works unless the block $E$ of $J$ on that side contains $x$. In that case $E$ also contains a member of $B$, so it crosses $H$.
* Since $E$ misses $A$, the other block of $J$ meets $A$. Indeed $A$ has at least two labels and $J$ has at most one singleton. As $H$ is unblocked, that other block cannot meet $B$, and it cannot contain $x$. It therefore lies wholly in $A$. The preserved split $A\mid(B\cup\{x\})$ separates the two blocks of $J$.

This checks all characters for the **same** change of tree. For the other characters the singleton limit ensures the opposite block meets $A$.

## Proof of the theorem

Assume all subfamilies of size at most three display. By the [three-state theorem of Lam, Gusfield and Sridhar](https://arxiv.org/abs/0905.1417), $F$ has a display. This is the only use of that theorem.

For each member of $F$, discard its completions blocked by $K$. At least one survives by compatibility with $K$. Call a surviving split **forced** if it is the sole remaining choice for its character. Every display containing that character and $K$ must expose the forced split.

Each forced split is unblocked by every member of $F$. To see this, take a display of its character, $K$ and the member in question. Also, any two forced splits occur together in a display by the same three-character hypothesis on their owners and $K$. In particular neither full split blocks the other.

Insert the forced splits one at a time. After each insertion retain the full split as an extra character. The preceding paragraph verifies exactly the hypotheses of the single-leaf move at every step. A split already present requires no change. Thus there is a common display of $F$ exposing all forced splits.

Choose for each member of $F$ a separating edge, using its forced split when applicable. Every chosen edge is unblocked by $K$, since for a member with two surviving choices both are unblocked. Contract all unchosen internal edges. The selected splits persist. No two state hulls of $K$ share an edge, since a shared edge would be blocked and pendant edges cannot be shared.

To separate hulls meeting only at vertices, use the refinement argument of PR #1478 §17 and desk #23784. At each shared vertex, the incident directions used by the different hulls are disjoint. Give each such hull a new vertex joining its directions and attach that vertex to the old one. Each hull now passes through its own vertex and avoids the old one. This can be done at all shared vertices, preserving every old edge split. The refined tree displays $K$ together with $F$. The converse follows by deletion.

## Sharpness

On five leaves take the three characters

$$
01\mid23\mid4,\qquad 02\mid34\mid1,\qquad 04\mid13\mid2.
$$

Here $01$ denotes the pair of leaves $0,1$, and similarly for the other pairs. Each two-character subfamily has a display. In the order first–second, first–third, second–third, use trees with respective cherry pairs $(01,34)$, $(23,04)$ and $(02,13)$. A cherry consists of two leaves adjacent to the same internal vertex.

A common display could be refined to a binary tree, which on five leaves has just two cherries. Each displayed character above needs at least one of its two pairs to be a cherry, by taking a separating edge and looking at its two-leaf side. All six pairs are distinct. Thus testing pairs alone does not suffice.

### Allowing one more singleton can invalidate the test

Even a single member of $F$ with two singletons can change the conclusion. On six leaves take

$$
D=01\mid23\mid4\mid5,\qquad P=034\mid15\mid2,\qquad Q=035\mid24\mid1,\qquad K=04\mid35\mid1\mid2.
$$

Here $F$ consists of $D,P,Q$. Write a full split by giving just one of its sides. The four possible completions of $D$ are $01,014,015,0145$. Respectively they are blocked by $P,P,K,Q$, as can be checked by intersecting the two blocks of the indicated character with both sides. Hence no common tree exists.

For each deletion the following choices give a display. Each entry gives the side of a separating split for its column.

| Omit | $D$ | $P$ | $Q$ | $K$ |
| --- | --- | --- | --- | --- |
| $D$ | — | 15 | 24 | 024 |
| $P$ | 01 | — | 24 | 35 |
| $Q$ | 23 | 15 | — | 04 |
| $K$ | 015 | 15 | 24 | — |

In each row the named sets are nested or disjoint. Join each to its least strict superset after adjoining all singletons and the full set. The resulting tree has the indicated splits. This example illustrates the hypothesis and does not improve the known four-state lower bound.

## Application to the marked table in PR #1478

Assume the earlier reductions through the missed-core argument of §24, lines 1868–1896 at the linked revision. On the marked set $A$ with its exterior marker, each of the four characters in $S=N(H)$ has two blocks and at most one singleton. Only the fifth member $K$ of $G_A$ remains, and its form is immaterial. The marked table on $G_A$ is incompatible, yet omitting any member of $S$ gives a display. Every three-character subfamily omits at least one member of $S$. The theorem contradicts incompatibility immediately.

This implication needs no further restriction on $K$ or on which completions of the four partial splits are blocked. It does not verify the preceding reductions in PR #1478.

Prepared by winsid96 with OpenAI Codex (GPT-6) for independent review.
