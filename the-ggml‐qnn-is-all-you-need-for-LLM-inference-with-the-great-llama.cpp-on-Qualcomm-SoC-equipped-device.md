## About ggml

1.[GGML](https://github.com/ggerganov/ggml) is a very <b>compact</b>/highly optimization pure C/C++ machine learning library. GGML is also the solid cornerstone of the amazing [whisper.cpp](https://github.com/ggerganov/whisper.cpp) and the magic [llama.cpp](https://github.com/ggerganov/llama.cpp). Compared to some well-known machine learning frameworks/libraries (e.g. Google TensorFlow, Microsoft ONNX, Meta PyTorch, Baidu PaddlePaddle......), GGML does <b>not</b> have much **complex/complicated/redundant**/… <b>encapsulation</b>, so it's <b>very very very useful/helpful/educational</b> for AI beginner although some PoC from our team has fully proves GGML is really a very very very powerful/compact machine learning library and can be used in real application or real complicated scenario on mobile/edge device. <!--By studying the internals of GGML, you will know what real AI is and what is behind LLM models and how these AI models work in less than 1 month(less than 2 weeks if your IQ is above 130 ------ the baseline IQ to enter [China's top university](https://en.wikipedia.org/wiki/Project_985)(China has a population of 1.4 billion and there are only about 50 top domestic universities), less than 1 week if your IQ is above 150 ------ original author of [FFmpeg](https://ffmpeg.org/), original author of [TensorFlow](https://github.com/tensorflow/tensorflow), original author of [TVM](https://github.com/apache/tvm), original author of [Caffe](https://github.com/BVLC/caffe), original author of [GGML](https://github.com/ggerganov/ggml)). Another thing, tracking code and coding with the GGML API in real task is a good way to study the internals of GGML.--> In general, GGML has following features:

- Written in C
- 16-bit float support
- Integer quantization support (4-bit, 5-bit, 8-bit, etc.)
- Automatic differentiation
- ADAM and L-BFGS optimizers
- Optimized for Apple Silicon
- On x86 architectures utilizes AVX / AVX2 intrinsics
- On ppc64 architectures utilizes VSX intrinsics
- <b>No third-party dependencies</b>
- <b>Zero memory allocations during runtime</b>
- [all in one source file](https://github.com/ggml-org/ggml/blob/d406ddb970f68fec6305807f4e8e2535caed1af4/src/ggml.c) and similar to [imgui](https://github.com/ocornut/imgui/blob/master/imgui.cpp)(this is just personal opinion from our team member and we really like it, this is a NEW coding style and the requirements for programmer is relatively high and very helpful for experienced programmer although this coding style may not be acceptable in large commercial IT companies because it violates some so-called principles of modern software engineering)

 There are three "killer/heavyweight" AI applications based on GGML:

- Audio2Text(aka ASR)  [whisper.cpp](https://github.com/ggerganov/whisper.cpp)
- Running LLM locally [ llama.cpp](https://github.com/ggerganov/llama.cpp)
- Ollama [Ollama](https://github.com/ollama/ollama)


 There are also some open source C/C++ open source AI projects/examples  based on GGML:
- Text2Image [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp)
- Text2Speech(aka TTS) [ bark.cpp](https://github.com/PABannier/bark.cpp)
- PowerInfer https://github.com/SJTU-IPADS/PowerInfer
- [X] Example of GPT-2 inference [examples/gpt-2](https://github.com/ggerganov/ggml/tree/master/examples/gpt-2)
- [X] Example of GPT-J inference [examples/gpt-j](https://github.com/ggerganov/ggml/tree/master/examples/gpt-j)
- [X] Example of LLaMA training [ggerganov/llama.cpp/examples/baby-llama](https://github.com/ggerganov/llama.cpp/tree/master/examples/baby-llama)
- [X] Example of Falcon inference [cmp-nct/ggllm.cpp](https://github.com/cmp-nct/ggllm.cpp)
- [X] Example of BLOOM inference [NouamaneTazi/bloomz.cpp](https://github.com/NouamaneTazi/bloomz.cpp)
- [X] Example of RWKV inference [saharNooby/rwkv.cpp](https://github.com/saharNooby/rwkv.cpp)
- [x] Example of SAM inference [examples/sam](https://github.com/ggerganov/ggml/tree/master/examples/sam)
- [X] Example of BERT inference [skeskinen/bert.cpp](https://github.com/skeskinen/bert.cpp)
- [X] Example of BioGPT inference [PABannier/biogpt.cpp](https://github.com/PABannier/biogpt.cpp)
- [X] Example of Encodec inference [PABannier/encodec.cpp](https://github.com/PABannier/encodec.cpp)
- [X] Example of CLIP inference [monatis/clip.cpp](https://github.com/monatis/clip.cpp)
- [X] Example of MiniGPT4 inference [Maknee/minigpt4.cpp](https://github.com/Maknee/minigpt4.cpp)
- [X] Example of ChatGLM inference [li-plus/chatglm.cpp](https://github.com/li-plus/chatglm.cpp)
- [X] Example of Qwen inference [QwenLM/qwen.cpp](https://github.com/QwenLM/qwen.cpp)
- [X] Example of YOLO inference [examples/yolo](https://github.com/ggerganov/ggml/tree/master/examples/yolo)
- [X] Example of ViT inference [staghado/vit.cpp](https://github.com/staghado/vit.cpp)
- [X] Example of multiple LLMs inference [foldl/chatllm.cpp](https://github.com/foldl/chatllm.cpp)
  
## About Qualcomm QNN
**QNN**(Qualcomm Neural Network, aka Qualcomm AI Engine Direct) SDK is verified to work with the following versions of the ML frameworks:

<ul>
<li>TensorFlow: tf-1.15.0, or tf-2.10.1 </li>
<li>TFLite: tflite-2.3.0 </li>
<li> PyTorch: torch-1.13.1</li>
<li> ONNX: onnx-1.11.0 </li>
</ul>


The Qualcomm® AI Engine Direct architecture is designed to be modular and allows for clean separation in the software for different hardware cores/accelerators such as the CPU, GPU and DSP that are designated as backends. Learn more about Qualcomm® AI Engine Direct backends here.

![Screenshot from 2024-04-14 11-42-14](https://github.com/zhouwg/kantv/assets/6889919/5d8de93a-7b02-4d6b-8b7f-19d2f829dd4d)

The Qualcomm® AI Engine Direct backends for different hardware cores/accelerators are compiled into individual core-specific libraries that come packaged with the SDK.


One of the key highlights of Qualcomm® AI Engine Direct is that it provides a unified API to delegate operations such as graph creation and execution across all hardware accelerator backends. This allows users to treat Qualcomm® AI Engine Direct as a hardware abstraction API and port applications easily to different cores.


The Qualcomm® AI Engine Direct API is designed to support an efficient execution model with capabilities such as graph optimizations to be taken care of internally. At the same time however, it leaves out broader functionality such as model parsing and network partitioning to higher level frameworks.

Qualcomm® AI Engine Direct API and the associated software stack provides all the constructs required by an application to construct, optimize and execute network models on the desired hardware accelerator core. Key constructs are illustrated by the Qualcomm AI Engine Direct Components - High Level View diagram.


![qnn-arch](https://github.com/zhouwg/kantv/assets/6889919/4f4881a6-9a91-4477-aeb2-193591375d75)

## About ggml-qnn

The ggml-qnn(aka llama.cpp QNN backend) is intended to accelerate LLM inference by the great llama.cpp on **Qualcomm SoC** equipped device, such as Android smartphone, WoA(Windows on ARM) device.

## How to build ggml‐qnn source code for Android and verify ggml-qnn backend on Qualcomm Snapdragon mobile SoC based Android smartphone

```  
  git clone https://github.com/kantv-ai/llama.cpp
  cd llama.cpp
  git checkout kantvai-ggmlqnn
  ./scripts/build-run-android.sh build          (it'll setup local build envs automatically and build the entire project)
  ./scripts/build-run-android.sh updateqnnlib   (upload Qualcomm's QNN binary runtime libs to Android phone)
  ./scripts/build-run-android.sh run_llamacli   (running llama-cli on Android pohone)
  ./scripts/build-run-android.sh run_testop     (running test-backend-ops on Android phone)
```

we can find that this backend works fine as expected from the log output  of "adb logcat | grep ggml-qnn".

## How to build ggml‐qnn source code for WoA(Windows on ARM) device

TBD

## Status
02/2025
 - <b>data path</b> of ggml-qnn backend works **pretty good** as expected with whisper.cpp and llama.cpp and the official command line tool "test-backend-ops" & "llama-cli" has verified on Xiaomi14(Qualcomm Snapdragon 8 Gen3 equipped Android phone)
  - Support OPs
    - GGML_OP_ADD: this is skeleton, we will try to overcome all relevant technical issues with this specified op. then we can expand other ggml ops according to expertise. this is why we <b>repeatedly emphasize "putting the main logic in one source file (ggml-qnn.cpp) before code  reconstruction</b> through complex C++ encapsulation".
  - NPU RPC feature([PoC has done in project KanTV](https://github.com/zhouwg/kantv/blob/ggml-qnn-quantize/core/ggml/llamacpp/ggml-qnn.cpp#L2193) on 04/2024)
    - enabled in [a special branch](https://github.com/kantv-ai/llama.cpp/tree/kantvai-ggmlqnn-npurpc), but there are some unknown issues

04/2024
 - <a href="https://github.com/zhouwg/kantv/issues/121">PoC:add QNN backend for Qualcomm mobile SoC</a>

## Roadmap
 - fix all relative issues in kantvai-ggmlqnn-npurpc branch
 - offload mulmat to Qualcomm Hexagon NPU(this is not a mandatory step for this project because there are many AI experts in upstream llama.cpp community) 

## General notes


- put main logic in [one single source file(ggml-qnn.cpp)](https://github.com/kantv-ai/llama.cpp/blob/kantvai-ggmlqnn/ggml/src/ggml-qnn/ggml-qnn.cpp) (because it's very **helpful** for other experienced programmers be involved  in dev activity which **similar to** what ggerganov did in [the very beginning of ggml.c](https://github.com/ggml-org/ggml/blob/d406ddb970f68fec6305807f4e8e2535caed1af4/src/ggml.c)/llama.cpp or what Intel did in [the very beginning of ggml-sycl.cpp](https://github.com/ggml-org/ggml/blob/c0052c1a35d6d467345f440c2620faa69d942339/src/ggml-sycl.cpp) )  or what Qualcomm did in [the very beginning of ggml-opencl.cpp](https://github.com/ggerganov/llama.cpp/blob/master/ggml/src/ggml-opencl/ggml-opencl.cpp) and enable it works pretty good  **before code reconstruction via C++**. pls **follow this coding style** and thanks for your cooperation.

- our implementation of ggml-qnn is mainly porting from <a href="https://github.com/pytorch/executorch">executorch</a>(the QNN backend's implementation in executorch comes from <b><a href="https://www.qualcomm.com/">Qualcomm</a></b>. we also got a meaningful help from <a href="https://github.com/XiaoMi/StableDiffusionOnDevice">XiaoMi-StableDiffusionOnDevice</a> and [**breakthrough** non-source-code help from chiwwang@Qualcomm Technologies Inc](https://github.com/zhouwg/kantv/issues/121#issuecomment-2036126962), so there is **NO IPR concern** with this "semi clean-room" implementation. BTW, any other similar PRs in upstream llama.cpp community are greatly welcomed so we can learning something from them.

of course,it's great that the official PR of ggml-qnn's implementation from Qualcomm's QTI/QuIC can been seen in the upstream llama.cpp community which similar to what Intel/Huawei/AMD/Moore Threads did in the upstream llama.cpp, or [PowerInfer team](https://github.com/SJTU-IPADS/PowerInfer) from [SJTU](https://en.sjtu.edu.cn) can open source their implementation of ggml-qnn in the future.

## Some known closed-source implementation of ggml-qnn
- https://github.com/SJTU-IPADS/PowerInfer


![Screenshot from 2025-02-14 18-32-56](https://github.com/user-attachments/assets/9ca1afa2-fae3-4350-b96d-cfe8bd9551bb)



- ...

**Updated news on 02-14-2024,22:43**


we just know that:Qualcomm engineers have been participating in llama.cpp development for some time now ;-) 

https://github.com/ggerganov/llama.cpp/discussions/8273#discussioncomment-11418311

https://github.com/ggerganov/llama.cpp/pull/10693


this is an amazing news for upstream llama.cpp community, hope the official PR of ggml-qnn from Qualcomm can be seen in the upstream llama.cpp community.

<!--
anyway, as a small llama.cpp learning team, before the official PR of ggml-qnn from Qualcomm can be seen in the upstream llama.cpp community,

_we'd like to continue to execute on roadmap before to succeed at final mission._(this sentence borrowed from Sam Altman)
-->

