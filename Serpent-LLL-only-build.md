To build only the Serpent and LLL libraries, together with associated executables and bindings use the `LANGUAGES` cmake option:

```
cmake <path to cpp-ethereum> -DLANGUAGES=1
```

Using this you need only the bare essential dependencies: Boost and GMP.

The various platform building pages have more information on dependency fulfilment.