# fast-collections

*by Khabib Shakhbanov, with contributions from the fast-collections community*

Python's standard library lacks many fundamental data structures and algorithms — which is not necessarily a bad thing. Whenever you need a specialized data structure such as a `trie`, a `B-tree`, or a `suffix array`, or anything beyond what the standard library provides, you either copy a slow pure-Python implementation or write your own risky version.

**fast-collections** fills those gaps with Rust implementations. You get production-ready data structures and algorithms that are orders of magnitude faster than anything you could write in pure Python — with a compact memory layout and full type annotations. fast-collections also provides the building blocks for composing your own algorithms and data structures. Writing such structures from scratch is **hard**: even if you know the theory, it's easy to miss edge cases or introduce subtle bugs, and pure-Python implementations are often slow anyway.

This documentation is written so that you don't merely use the library, but also understand what it is and why you might need it. We were inspired by how Rust documents its own ecosystem, and we want to create documentation in the same spirit — as a book full of examples, and more.
