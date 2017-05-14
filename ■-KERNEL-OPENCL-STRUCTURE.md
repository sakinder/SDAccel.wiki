A basic kernel: hello_kernel.cl

```OpenCL

__kernel void hello_kernel(__global char16 *msg) {
*msg = (char16)('H', 'e', 'l', 'l', 'o', ' ',
'k', 'e', 'r', 'n', 'e', 'l', '!', '!', '!', '\0');
}
```

* Every kernel declaration must start with __kernel.
* Every kernel function must return void.
* Some platforms won’t compile kernels without arguments.