Welcome to the ggml-qnn wiki, all technical docs about ggml-qnn can be found at here.

we currently focus on <a href="https://github.com/kantv-ai/llama.cpp/blob/kantvai-ggmlqnn/ggml/src/ggml-qnn/ggml-qnn.cpp"> ggml-qnn's implementation</a> which alreay is a functional implementation and has verified with the official llama-cli and test-backend-ops command line tool on Qualcomm Snapdragon 8 Gen3 equipped Android phone. we'd like to provide a <b>concise</b>(means NO complex/complicated/redundant/… encapsulation) open source <b>reference implementation </b> of <a href="https://github.com/kantv-ai/llama.cpp/wiki/the-ggml%E2%80%90qnn-is-all-you-need-for-LLM-inference-with-the-great-llama.cpp-on-Qualcomm-SoC-equipped-device">ggml-qnn backend</a> and build public good for the great <a href="https://github.com/ggerganov/llama.cpp/">llama.cpp community</a>.

core team member:



- a former system software programmer of Android @[UniSoC](https://www.unisoc.com/en_us/) & @Xiaomi whom have very limited knowledge about hardcore AI tech
<!--
- one is from XiDian University whom is very busy
- one is from China's top IT company(generally speaking, we call them as IT factory in China) whom is very busy

-->

our implementation of ggml-qnn is mainly porting from <a href="https://github.com/pytorch/executorch">executorch</a>(the QNN backend's implementation in executorch comes from <b><a href="https://www.qualcomm.com/">Qualcomm</a></b>), especially got [**breakthrough** help from chiwwang@Qualcomm Technologies Inc](https://github.com/zhouwg/kantv/issues/121#issuecomment-2036126962). we also got a meaningful help from <a href="https://github.com/XiaoMi/StableDiffusionOnDevice">XiaoMi-StableDiffusionOnDevice</a>.

our implementation of ggml-qnn <b>might be the first open-source implementation of ggml-qnn</b> in the llama.cpp community, any programmers/developers/experts/device-ai tech enthusiast interested in ggml-qnn can contribute ideas or codes here, all we did here will be seen in the upstream llama.cpp community, thanks for you help.

of course, it's great that Qualcomm's QTI/QuIC can submit an official PR of ggml-qnn's implementation to the upstream llama.cpp which similar to what Intel/Huawei/AMD/Moore Threads did in the upstream llama.cpp community.
