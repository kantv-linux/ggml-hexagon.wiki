key-point:

a 3x 2 f32 matrix which means 3 rows and 2 columns.

in ggml, it could be created from:
```
struct ggml_tensor* matrix = ggml_new_tensor_2d(ctx, GGML_TYPE_F32, 2, 3);

which 

ne[0] = 2
ne[1] = 3

```

we need to do transpose when offloading mulmat to QNN backend(this already mentioned from a forked llama.cpp project which from a Chinese programmer).

now our team already know how to do that correctly with QNN backend.

