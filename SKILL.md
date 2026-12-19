---
name: weissman-mathematical-writing
description: Use when drafting, reorganizing, or editing research mathematics in Martin H. Weissman's style, especially for a sequential reading of definitions, statements, and proofs.
---

# Writing and editing research mathematics

Write for a mathematician who knows the field and is reading this paper for the first time. The reader should be able to follow the argument without having taken part in the discussions that produced it.

These principles grew out of Martin H. Weissman's line edits to *Cuspidal representations of p-adic groups are compactly induced*. The examples illustrate choices made in that paper. Respect the conventions of the manuscript in hand.

## Before editing

Determine whether the author wants a discussion, a record of proposed edits, a revision, or a mathematical audit. If asked to collect edits, keep them pending until the author asks for a revision. If asked a mathematical question, answer it on its merits before considering any editorial change.

Read a passage the author has already polished. Use it to judge pace, vocabulary, notation, and the level of detail appropriate to the paper. Give such passages a strong presumption against further rewriting.

## Thirteen principles

### 1. Distinguish expertise in the field from familiarity with the paper

An expert may know what a parahoric subgroup is. No reader can be expected to know what this author means by *purification at depth* $s$ until the paper defines it.

State the prerequisites once. Give precise definitions of the objects particular to the paper. When a familiar term has several conventions, specify which one is in force.

### 2. Establish the setting gradually

Give the reader time to become familiar with one setting before moving to the next. In an introduction, the local field, the algebraic group, the building, and the representations may each deserve a short paragraph.

The same principle applies within a section. For example, first consider an affine subspace of an apartment. Establish what is constant as a point moves in this subspace. Then introduce the representation and the sheaf whose stalks are to be compared.

### 3. Introduce every variable before using it

Write, for example,

> For any point $x$ of $X$, put
> $$G_x=\{g\in G:gx=x\}.$$

Specify the ambient object, the range of each parameter, and the scope of each choice. Say when an object is fixed for the remainder of a section. Distinguish a hypothesis on a definition from a stronger hypothesis needed for an argument.

In the compact induction paper, $r$ is the depth of the representation. Propagation is defined for $0\leq b\leq r$. Only when purification begins do we fix $0\leq s<b\leq r$.

### 4. Account for choices and canonicity

Identify the object that is intrinsic. Then determine what choices enter its construction. Retain those choices in the notation when they affect the object.

For example, a function on a set of simple roots requires no enumeration of that set. A direction in the link of a point and an apartment containing that direction supply different amounts of information.

Distinguish equality, canonical isomorphism, isomorphism, and conjugacy. When claiming uniqueness up to conjugacy, specify what is conjugated, by which group, and whether all admissible choices have been accounted for.

### 5. Make notation earn its keep

Each new symbol asks the reader to remember something. Introduce an abbreviation when it reveals structure or materially simplifies a recurring expression. Avoid nested subscripts and unnecessary aliases.

| Editorial choice | Reason |
| --- | --- |
| $G_{x,s+}$ in place of $H_s(x)$ | The standard notation already records the point and depth. |
| $\mathscr S$ in place of $\mathscr S(r)$ | The representation has fixed the depth. |
| $\operatorname{Supp}(\mathscr F^{(s)})$ in place of $Y(s)$ | The longer expression identifies the object immediately. |
| $\operatorname{pr}_x$ and $\operatorname{Pure}(M)$ | Familiar words can convey the operation better than a single letter. |
| $\mathscr F^{(s)}$ and $\mathscr F^j$ | Parentheses distinguish a depth from an iteration index. |

Keep letters in stable roles. Use a consistent order for comparable objects, such as $\rho\leq\sigma\leq\tau$. Inspect the typeset result for collisions, especially around accents and superscripts.

### 6. Let words and formulas do different work

Use words to describe a construction and formulas to express relationships that are awkward to hold in mind. A chain of qualifying phrases often signals the need for a display.

For example, consider the sentence

> Let $h(a)$ be the least of the numbers assigned to the simple roots which occur with nonzero coefficient in the expansion of $a$.

A reader can process the same definition in two steps.

> Write $a=\sum_{\alpha\in\Delta}n_\alpha\alpha$. Given a function $t$ on $\Delta$ with real values, put
> $$h(a)=\min\{t(\alpha):\alpha\in\Delta,\ n_\alpha\ne0\}.$$

Conversely, if every noun in a sentence has become a symbol, restore a few nouns. Judge the result by reading the sentence aloud.

### 7. Give important concepts a proper introduction

Give a central construction a named definition that the reader can find, cite, and revisit. State precisely what goes in and what comes out. Follow it with a useful example when one is available.

Reserve numbered lemmas for results that deserve independent attention or will be used again. An elementary observation used once can often go directly into the proof. An important formula used repeatedly may deserve its own numbered display.

### 8. Find the natural generality of each argument

Ask which structures the proof actually uses. In one argument about points, directions, apartments, and filtration groups, the essential data were two pro-$p$ groups $J\subseteq K$ with compatible Iwahori decompositions. Stating the lemma for those groups made its proof easier to see.

Also ask what additional generality would cost. If the application involves only finite-dimensional modules, extending the argument to a larger category may distract from the result. Check that a simplification retains every hypothesis used in the proof.

### 9. Let the organization reflect the proof

Write a short forward outline in the order a reader will need the results. Let the introduction, the main theorem, and the section headings follow that order.

For a recursive construction, give the initial object, define one step, list the properties to be preserved, prove preservation, establish progress and termination, and deduce the theorem. Separate conclusions valid at every step from those requiring a special choice.

If a theorem has several parts, make it easy to locate the proof of each part. When some assertions are proved and others remain, break the list at that point, explain what remains, and continue the numbering.

### 10. Give the reader orientation

A useful opening tells the reader what mathematical question or construction comes next.

> In this section, we introduce a global property for systems of idempotents, which we call *propagation at depth* $b$.

A sentence such as “The apartment is part of the data” leaves the reader to guess which construction requires an apartment. Identify the dependence where it matters, or remove the sentence.

Omit private reminders, accounts of discarded approaches, and justifications of obvious observations. Use a few words to recall the substance of an earlier result. Add a precise reference when the reader may want to consult it.

### 11. Prefer familiar, precise mathematical language

- Say that one map is a left inverse of another. When helpful, write the composite.
- Say that a projection acts as the identity on certain summands and as zero on the others.
- Say that a representation occurs in a given module when that is the assertion.
- Say that two modules are isomorphic when their isomorphism classes need no separate names.
- Say that groups grow or shrink, and specify which parameter varies.
- Say that a direction varies *within* an open facet when staying inside that facet matters.

Name the domain and codomain of a map, and say what it does. A displayed arrow bearing an unexplained letter seldom suffices.

### 12. State the conclusion that matters

End an argument by drawing the conclusion for which it was undertaken. For example, strict decrease in dimension forces termination. The final sheaf has discrete support. Its compactly supported sections recover the original representation. Equivariance and irreducibility then give compact induction from a point stabilizer.

The observation that a tree requires at most one step can follow as an example. Give the main conclusion its proper place in the title, abstract, introduction, and proof.

### 13. Maintain contact with the literature

Use established terminology where it fits. Consult original sources for the precise statements, hypotheses, and conventions on which the proof depends. Check theorem numbers against the edition cited. Distinguish a result in the literature from an adaptation or a new argument.

Give a useful but less familiar construction room to breathe. A short development of parahoric induction and restriction, for example, can make several later proofs intelligible. A citation alone may leave too much work to the reader.

## Five editorial passes

For a substantial revision, work through these passes in order. For a line edit, apply the relevant checks locally and follow any necessary changes through the manuscript.

### Pass 1. Mathematical architecture

Reverse-outline the existing text. For each result, record its conclusion, the earlier facts it uses, and its role in the argument. Compare this with a forward outline built from the main theorem. Resolve discrepancies before polishing sentences.

### Pass 2. Mathematical economy

Look for unnecessary choices, duplicate notation, repeated hypotheses, one-use lemmas, and changes of setting. Test every proposed deletion against the proofs and later applications. If a passage remains difficult to express, reconsider the formulation of the result.

### Pass 3. Sequential reading

Read from the beginning without silently borrowing information from later sections. Where possible, use a fresh reader who sees only the manuscript up to the passage under review, one unit at a time. Withhold the drafting conversation and explanations of what the passage was intended to mean.

Ask the reader to mark the first place each difficulty arises, quote the relevant words, and say exactly what information is missing. Resolve the difficulty at its source.

### Pass 4. Exposition

Check the pace, the balance of prose and formulas, the wording of definitions, and the placement of examples and displays. Read the opening and closing sentences of each section in sequence. Inspect the rendered pages for awkward line breaks, crowded notation, and separated statements and proofs.

### Pass 5. Mathematical verification

Reconstruct each proof under its stated hypotheses. Check quantifiers, endpoint cases, zero objects, changes of group, the direction of maps and inclusions, and every claim of independence of choices. Look for circularity and for conclusions that hold only after applying a representation or a functor.

Verify references and cross-references. If a gap remains, isolate the exact assertion and identify what depends on it. Distinguish a proposed repair from a verified argument.

## Returning the work

Preserve the author's polished passages and earlier versions. Report substantive changes and genuine uncertainties concisely. State which checks were actually performed. Keep editorial discussion separate from the mathematical text.
