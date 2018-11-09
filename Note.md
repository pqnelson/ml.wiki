Random references/notes I think will be useful.

# Strings

- [How to implement strings](http://beza1e1.tuxen.de/strings.html)

# Struct Inheritance

Strict aliasing rules denies us the ability to write:

```c
struct foo {
    int a;
    void (*calculate)(struct foo *);
};
struct bar {
    int a;
    void (*calculate)(struct foo *);
    double b;
};
void do_thing(struct foo *a)
{
    a->calculate(a);
}

/* problem!!! */ 
void foo_calculate(struct foo *a)
{
    struct bar *b = (struct bar*)a;
}
```

The solution is to write:

```c
struct bar {
    struct foo foo;
    double b;
};
```

Then casting `(struct bar*)a` works as expected; one just needs to be careful about struct packing. This conforms to the C standard (as [Bob Nystrom noted](http://www.craftinginterpreters.com/strings.html)):

> § 6.7.2.1 13
> 
> Within a structure object, the non-bit-field members and the units in which bit-fields reside have addresses that increase in the order in which they are declared. **A pointer to a structure object, suitably converted, points to its initial member (or if that member is a bit-field, then to the unit in which it resides), and vice versa. There may be unnamed padding within a structure object, but not at its beginning.**

Emphasis added.

- [Best way to implement struct polymorphism](https://stackoverflow.com/questions/34801992/best-way-to-implement-struct-polymorphism)