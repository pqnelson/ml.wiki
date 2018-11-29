Just as, say, Java compiles down to bytecode to be run on a virtual machine, functional programming languages similarly compile down to some bytecode. But functional languages confusingly use the term "abstract machine" instead of "virtual machine", even though there's not really much of a difference between the two.

Really, abstract machines are where the "rubber meets the road". Want to change semantics from eager evaluation to lazy? It's in the abstract machine. Swap out the garbage collector? Look at the abstract machine.

There has been some attempt to systematically study abstract machines.

# Basic Structure

The basic structure of an abstract machine is like that of a virtual machine (usually a stack machine) or CPU (at least, mimicking its [instruction cycle](https://en.wikipedia.org/wiki/Instruction_cycle)). There's some limited "instruction set", some binary bytecode or low-level "assembly code", a main loop which schematically looks like:

```c
void main_loop(struct MachineState *state, bytecode *program, size_t programSize) {
    bool isRunning = true;
    size_t ip = 0;
    while (isRunning) {
        switch(program[ip]) {
            case /* instruction 1 */:
                isRunning = instruction_1(state, program, programSize, &ip); 
                break;
            // other cases
            case INST_TERMINATE:
                isRunning = false;
                break;
            default:
                // panic!!!
        }
    }
}
```

There are other ways to do this, e.g., using function pointers to try to emulate threaded code. (It's unclear to me if using inline assembly and `goto` to avoid function calls would be faster/better --- i.e., if coroutines would be superior in performance.)

```c
typedef void (*Instruction)(struct MachineState *state);

void main_loop(struct MachineState *state, Instruction *program) {
    while (NULL != program) {
        (*program)(state); // run the current instruction
        program++; // then move onto the next one
    }
}
```

(Perhaps using inline functions would be the best of both worlds? The advantage of making a function for each instruction is that it makes unit testing easier. The disadvantage is it can penalize performance noticeably. The approach to take is (i) make it work, (ii) make it fast.)

There is no typechecking at the abstract machine level, it is all done at the previous stages.

But there is a need for memory management via garbage collection.

# Overviews

- Beniamino Accattoli [The Complexity of Abstract Machines](https://arxiv.org/abs/1701.00649), 15 pages
- Małgorzata Biernacka & Olivier Danvy,
  [A concrete framework for environment machines](http://www.brics.dk/RS/06/3/BRICS-RS-06-3.pdf)
  shows how lambda calculus with explicit substitution is "the same" as an abstract machine.

### SECD Machine

Landin's SECD machine was the first "abstract machine" for functional programming languages, at least _in theory_.

- Olivier Danvy [A Rational Deconstruction of Landin's SECD Machine](http://www.brics.dk/RS/03/33/BRICS-RS-03-33.pdf), 32 pages
- Olivier Danvy, Kevin Millikin [A Rational Deconstruction of Landin's SECD Machine with the J Operator](https://arxiv.org/abs/0811.3231)

### Categorical Abstract Machine

- Ralf Hinze, [The Categorical Abstract Machine: Basics and Enhancements](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.71.3358&rep=rep1&type=pdf), a great "tutorial" introduction focusing on practicalities rather than airy category theoretic presentation
- Cousineau, Curien, Mauny, [The Categorical Abstract Machine](https://core.ac.uk/download/pdf/82453178.pdf) first introduces the thing

### ZINC Machine

A slight optimization of the CAM.

- X. Leroy, [The ZINC experiment: an economical implementation of the ML language](https://hal.inria.fr/inria-00070049/document)

### Krivine Machine

- Wouter Swierstra [From Mathematics to Abstract Machine: A formal derivation of an executable Krivine machine](https://arxiv.org/abs/1202.2924)

### Warren Abstract Machine

- Brandon Bohrer, Karl Crary [TWAM: A Certifying Abstract Machine for Logic Programs](https://arxiv.org/abs/1801.00471)

### Three Instruction Machine

- Jon Fairbairn, Stuart Wray, [Tim: A simple, lazy abstract machine to execute supercombinators]()

### G-Machine

This has various enhancements, the spineless G-machine and the spineless tagless G-machine (STG-machine for short). From what I understand, the first people who worked on G-machines for graph reduction were:

- Johnsson, T., [Efficient compilation of lazy evaluation](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.47.4238&rep=rep1&type=pdf), and
- Augustsson, L., "A compiler for Lazy ML" [citation](https://dl.acm.org/citation.cfm?id=802038)

Subsequent reviews and enhancements culminated in the STG:

- RB Kieburtz,
  [The G-Machine](https://digitalcommons.ohsu.edu/cgi/viewcontent.cgi?article=1134&context=csetech)
- GL Burn, SL Peyton Jones, JD Robson,
  [The Spineless G-Machine](https://www.researchgate.net/profile/Simon_Peyton_Jones/publication/234800678_The_spineless_G-machine/links/55db400f08aeb38e8a8b81f1/The-spineless-G-machine.pdf)
- Simon Peyton-Jones [Implementing lazy functional languages on stock hardware: the Spineless Tagless G-Machine](https://www.microsoft.com/en-us/research/wp-content/uploads/1992/04/spineless-tagless-gmachine.pdf)

# Calling Conventions

There are two main calling conventions for functional programming languages: push/enter for eager evaluation or call-by-value strategies, and eval/apply for lazy evaluation. Or rather, this is where they excel. We could, if we really wanted, create a lazy push/enter scheme (or an eager eval/apply scheme), but this is really "swimming against the current". Marlow and Peyton-Jones discuss the two strategies.

- Simon Marlow & Simon L. Peyton Jones.
  "Making a fast curry: push/enter vs. eval/apply for higher-order languages."
  [Eprint](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/eval-apply.pdf), 35 pages.
- Maciej Piróg, Jeremy Gibbons,
  "From Push/Enter to Eval/Apply by Program Transformation".
  [arXiv:1606.06380](https://arxiv.org/abs/1606.06380)

- Beniamino Accattoli, Giulio Guerrieri [Implementing Open Call-by-Value (Extended Version)](https://arxiv.org/abs/1701.08186), 39 pages
- Stephen Chang, David Van Horn, Matthias Felleisen, 
  "Evaluating Call-By-Need on the Control Stack".
  [arXiv:1009.3174](https://arxiv.org/abs/1009.3174)

### Formal Verification

- Fabian Kunze, Gert Smolka, Yannick Forster [Formal Small-step Verification of a Call-by-value Lambda Calculus Machine](https://arxiv.org/abs/1806.03205), 20 pages

# Abstracting Abstract Machines

David van Horn and Matt Might seemed to have invented the notion of "abstracting abstract machines". The first papers they wrote on the subject are:

- David Van Horn and Matthew Might,
  "Abstracting abstract machines: a systematic approach to higher-order program analysis."
  [arXiv:1105.1743](https://arxiv.org/abs/1105.1743), 8 pages (includes discussion of "abstract garbage collection")
- David Van Horn and Matthew Might, 
  "Systematic abstraction of abstract machines".
  [arXiv:1107.3539](https://arxiv.org/abs/1107.3539), 39 pages

Follow up papers appeared:

- J. Ian Johnson, Nicholas Labich, Matthew Might, David Van Horn,
  "Optimizing Abstract Abstract Machines".
  [arXiv:1211.3722](https://arxiv.org/abs/1211.3722), 12 pages
- J. Ian Johnson, David Van Horn,
  "Abstracting Abstract Control (Extended)".
  [arXiv:1305.3163](https://arxiv.org/abs/1305.3163), 14 pages
- David Darais, Nicholas Labich, Phuc C. Nguyen, David Van Horn,
  "Abstracting Definitional Interpreters".
  [arXiv:1707.04755](https://arxiv.org/abs/1707.04755), 25 pages.

# Verification

- Ranjit Jhala, Rupak Majumdar, Andrey Rybalchenko,
  "HMC: Verifying Functional Programs Using Abstract Interpreters".
  [arXiv:1004.2884](https://arxiv.org/abs/1004.2884), 12 pages
- Sigurd Schneider, Gert Smolka, Sebastian Hack,
  "Verifying Programs via Intermediate Interpretation".
  [arXiv:1705.06738](https://arxiv.org/abs/1705.06738), 37 pages.

# Algebraic Data Types

- Danko Ilik, [The exp-log normal form of types](https://arxiv.org/abs/1502.04634)
- Tuan-Hung Pham, Andrew Gacek, Michael W. Whalen,
  [Reasoning about Algebraic Data Types with Abstractions](https://arxiv.org/abs/1603.08769)
- Hossein Hojjat, Philipp Rümmer [Deciding and Interpolating Algebraic Data Types by Reduction](https://arxiv.org/abs/1801.02367)
- Peter J. Stuckey, Martin Sulzmann, [Type Inference for Guarded Recursive Data Types](https://arxiv.org/abs/cs/0507037) --- guarded recursive data types are a generalization of algebraic data types
- J. Garrett Morris [Variations on Variants](https://arxiv.org/abs/1612.08203) ADTs are (possibly recursive) variant types