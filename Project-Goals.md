*Lurch* aims to be a piece of software that can read students' mathematical reasoning and quickly give them feedback that helps them learn to do such reasoning better.  (See [a chapter](https://pdfs.semanticscholar.org/9679/6462f47348a3d81326e706f6d334e5eda0c2.pdf) in [Beyond Lecture](https://www.maa.org/press/ebooks/beyond-lecture), a [2017 paper](https://link.springer.com/chapter/10.1007/978-3-319-62075-6_19) on the UI, a [2013 paper](https://www.semanticscholar.org/paper/Lurch%3A-a-word-processor-that-can-grade-students'-Carter-Monks/a24bcb4beb4086b40cdf335e4362dff354bab561) on the desktop version, a [2013 paper](http://ceur-ws.org/Vol-1010/paper-23.pdf) on how that version uses [OpenMath](http://www.openmath.org), some project-wide GitHub [documentation](https://lurchmath.github.io/site/index.html), the current [desktop version](http://lurchmath.org), and that version's [Advanced Users' Guide](http://lurchmath.org/AUG-v1.html).)

This goal motivates the following requirements for the deductive engine.  Each goal will be justified in this wiki.

## Feature Requirements

The LDE must be able to
 1. receive an ordered tree as input, from which it attempts to deduce the user's mathematical meaning,
 2. construct a tree representing that mathematical meaning and generate syntactic feedback about the success and/or failure of this attempt,
 3. process that constructed meaning and generate semantic feedback about the results, and
 4. return all feedback, referencing any relevant node or nodes in the input and output tree in a way that is helpful to the user.

In item 1, we require LDE input to be an ordered tree because the LDE supports mathematical content and document structure content, both of which are, by nature, hierarchical data.  In item 2, we say that the LDE constructs meaning in a tree separate from the input tree so that there is flexibility in how the input is interpreted or altered as its meaning is constructed.  For example, one input node might be a single mathematical expression represented as text, whose meaning is an entire hierarchy in its own right.

We have already given justification for item 3; it is the pedagogical purpose of the entire project.  Of course, such feedback must be able to be shown to the user by the client in a way that enables the user to identify which part or parts of the user's input or which meaning that was constructed from that input the feedback is discussing, or the user cannot benefit from the feedback.  For this reason, item 4 stipulates that the LDE will usually associate each piece of feedback with one or more input nodes and/or meaning; this is a client-agnostic way of telling the client the locus of the feedback.

One of the primary goals of *Lurch* is to generate feedback as a result of validating steps of work in a proof.  For this reason we will refer to the collective activity of item 3 as *validation.*  All semantic feedback is constructed as a result of validation.  

Another type of generated feedback includes syntax errors and the results of attempting to interpret the user's input in item 2.  For this reason we will refer to the collective activity of item 2 as *interpretation.* All syntactic feedback is constructed as a result of interpretation. 

Other forms of feedback can also expose the inner workings of the LDE (such as which modifiers were applied to which input nodes, which premises were auto-detected, which metavariable instantiations were auto-provided, etc.).  Feedback in each of these cases can be classified as either syntactic or semantic depending on whether it is generated via item 2 or item 3, respectively.

## Design Style

In addition to feature-oriented goals, we also have stylistic goals: elegance and simplicity of design.  There are several reasons for these two stylistic goals.

 * They make *Lurch* easier to explain to students or  in other documentation,
 * they make *Lurch* easier to test because it has fewer unusual corner cases or special circumstances,
 * they make *Lurch* easier to implement for the same reason, and
 * a design that's easier to contemplate in one's head as a whole gives us greater confidence in it.