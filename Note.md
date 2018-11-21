Random references/notes I think will be useful.

- [Portable C](#portable-c)
- [Strings](#strings)
- [Struct Inheritance](#struct-inheritance)

# C Related
## Portable C

**Definition** ([Urbanik](https://web.archive.org/web/20170809062642/http://nicku.org/c-for-engineers/lectures/portable-and-safe-programming-handout.pdf))**.** A "portable program" can be compiled and will run successfully on many different
(a) compilers,
(b) operating systems, and
(c) hardware platforms
with _little or no change_ to the source code. (End of Definition)

- A. Dolenc, A. Lemmke, D. Keppel, [Notes On Writing Portable Programs In C](http://www.maultech.com/chrislott/resources/cstyle/portableC.html)
- [Stack Overflow thread](https://stackoverflow.com/questions/2303516/writing-a-portable-c-program-which-things-to-consider)
- [C Portability from weird machines](https://begriffs.com/posts/2018-11-15-c-portability.html)

From (one of these), I learned about [`perror`](http://man7.org/linux/man-pages/man3/perror.3.html) which appears to be the same as `fprintf(stderr, "%s\n", strerror(errno))` ([SO](https://stackoverflow.com/a/12102357)).

## Strings

- [How to implement strings](http://beza1e1.tuxen.de/strings.html)

## Struct Inheritance

Strict aliasing rules denies us the ability to write:

```c
struct base {
    int id;
    void (*calculate)(struct base *);
};

struct derived {
    int id;
    void (*calculate)(struct base *);
    double inflation;
};

void do_thing(struct base *a)
{
    a->calculate(a);
}

/* problem!!! */ 
void derived_calculate(struct derived *a)
{
    struct base *b = (struct base*)a;
    b->calculate(b);
}
```

The solution is to write:

```c
struct derived {
    struct base super;
    double inflation;
};
```

Then casting `(struct bar*)a` works as expected; one just needs to be careful about struct packing. This conforms to the C standard (as [Bob Nystrom noted](http://www.craftinginterpreters.com/strings.html)):

> § 6.7.2.1 13
> 
> Within a structure object, the non-bit-field members and the units in which bit-fields reside have addresses that increase in the order in which they are declared. **A pointer to a structure object, suitably converted, points to its initial member (or if that member is a bit-field, then to the unit in which it resides), and vice versa. There may be unnamed padding within a structure object, but not at its beginning.**

Emphasis added.

- [Best way to implement struct polymorphism](https://stackoverflow.com/questions/34801992/best-way-to-implement-struct-polymorphism)

# ML

## Type Inference/Checking

Type inference boils down to two steps: (i) constraint generation, (ii) unification. Put slightly differently: setting up equations, then solving them.

- Joshua Dunfield, Neelakantan R. Krishnaswami [Complete and Easy Bidirectional Typechecking for Higher-Rank Polymorphism](https://arxiv.org/abs/1306.6032) 13 pages, plus a small 78 page appendix
- Luca Cardelli's [Basic Polymorphic Typechecking](http://lucacardelli.name/Papers/BasicTypechecking.pdf), 29 pages
- Eli Bendersky's [Typechecking](https://eli.thegreenplace.net/2018/type-inference/) (blogpost)
- Danny Gratzer's [An Explanation of Type Inference for ML/Haskell](https://jozefg.bitbucket.io/posts/2015-02-28-type-inference.html)