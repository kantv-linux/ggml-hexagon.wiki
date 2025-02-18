there are two key-points in properly handling how to offload mulmat to the QNN backend in ggml-qnn

## 1. transpose

a 3x2 f32 matrix which means 3 rows and 2 columns.

in ggml, it could be created from:
```
struct ggml_tensor* matrix = ggml_new_tensor_2d(ctx, GGML_TYPE_F32, 2, 3);

```

which like this:

```
    +---+---+
    | 0 | 1 |
    +---+---+
    | 2 | 3 |
    +---+---+
    | 4 | 5 |
    +---+---+ 
with
ne[0] = 2
ne[1] = 3

``` 


there is gap between ggml mulmat and QNN mulmat,we need to perform a transpose operation when offloading mulmat to QNN backend.


### 2. limitation of QNN

as @centwang [mentioned from MS's ONNX community](https://github.com/microsoft/onnxruntime/pull/22639#issue-2620522447):

_ONNX's MatMul is same as numpy.matmul, which supports input tensors with rank >= 1. But **QNN's MatMul can only support input tensors with rank >= 2**. This PR is to add MatMulOpBuilder for QNN EP to build QNN graph to support all possible cases of ONNX's MatMul, by adding Reshape nodes if necessary, e.g., if Reshape 1D input to 2D if exists, and Reshape output to expected shape at the end._

also described(not a very clear explanation) in QNN SDK tech doc:

![Image](https://github.com/user-attachments/assets/d7b2143e-8135-4b00-983c-15eaab1ef4da)

## 3.Status

 now our team already know how to handle two-dimensional matrix correctly with a clean-room(with help from Google search) implementation(we wrote a self-made command line tool for purpose of test/verify/validate...) .

<!--
we'd like to open relative source code after our **initial PR**(which already verified with the official llama-cli and test-backend-ops command line tool on Snapdragon based Android phone) can be accepted in the upstream llama.cpp community.we know this thought probably doesn't make sense and we hope this "semi clean-room" and concise implmentation of ggml-qnn could be a good starting-point of ggml-qnn in the upstream llama.cpp community.


we also hope this "semi clean-room" and concise implementation of ggml-qnn can be accepted and could be a good starting-point of ggml-qnn before the official PR of ggml-qnn from Qualcomm can be seen in the upstream llama.cpp community.


anyway, before the official PR of ggml-qnn from Qualcomm can be seen in the upstream llama.cpp community, as we said in our second PR:

_we'd like to continue to execute on roadmap before to succeed at final mission._(this sentence borrowed from Sam Altman)
-->

we clearly know that these knowledge is very simple for the real AI expert, but we think our effort in ggml-qnn can be considered an example of GGML way:

_try crazy ideas, build wild demos, and push the edge of what’s possible._



btw, de-quantize in function ggml_qnn_mul_mat is another topic(in the fact, there already perfect implementation in ggml's internal), we will discuss it in another issue here.


## 3.Acknowledgement

thanks to the following refs:


https://github.com/microsoft/onnxruntime/pull/22639

https://github.com/pytorch/executorch/blob/main/backends/qualcomm/builders/op_matmul.py

we'd like to express our thanks to a Chinese programmer whom has already mentioned the first key-point in the comments of our second PR in the upstream llama.cpp community.

<!--
 at the same time, we still think that this Chinese programmer could contribute meaningful idea or source code in our first PR or second PR in the upstream llama.cpp community directly rather than hard-fork our first PR and then claim that our work is a duplicated effort. anyway, we sincerely respect the freedom of everyone in llama.cpp community and we agree that's also the GGML way.-->

<!--
https://discuss.pytorch.org/t/support-of-dynamic-and-static-shape-in-one-module/208561
-->