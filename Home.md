Welcome to the ggml-qnn wiki, all technical docs about ggml-qnn can be found at here.

## Background
we currently focus on <a href="https://github.com/kantv-ai/llama.cpp/blob/kantvai-ggmlqnn/ggml/src/ggml-qnn/ggml-qnn.cpp"> ggml-qnn's implementation</a> which alreay is a functional implementation and has <b>verified</b> with the official llama-cli and test-backend-ops command line tool on Qualcomm Snapdragon 8 Gen3 equipped Android phone. we'd like to provide a <b>concise</b>(means NO complex/complicated/redundant/… encapsulation) open source <b>reference implementation </b> of <a href="https://github.com/kantv-ai/llama.cpp/wiki/the-ggml%E2%80%90qnn-is-all-you-need-for-LLM-inference-with-the-great-llama.cpp-on-Qualcomm-SoC-equipped-device">ggml-qnn backend</a> and build public good for the great <a href="https://github.com/ggerganov/llama.cpp/">llama.cpp community</a>.

our implementation **put main logic in one single source file(ggml-qnn.cpp)** because it's very **helpful** for other experienced programmers be involved  in dev activity which **similar to** what ggerganov did in [the very beginning of ggml.c](https://github.com/ggml-org/ggml/blob/d406ddb970f68fec6305807f4e8e2535caed1af4/src/ggml.c)/llama.cpp or what Intel did in [the very beginning of ggml-sycl.cpp](https://github.com/ggml-org/ggml/blob/c0052c1a35d6d467345f440c2620faa69d942339/src/ggml-sycl.cpp) or what **Qualcomm** did in [the very beginning of ggml-opencl.cpp](https://github.com/ggerganov/llama.cpp/blob/master/ggml/src/ggml-opencl/ggml-opencl.cpp). another main reason of this coding style is we think <b>this will make the developers' workflow more easily</b>: 
- try to overcome all relevant technical issues/difficulties with a specified op GGML_OP_ADD or GGML_OP_MUL_MAT
- then expand other ggml ops accordingly with team-work from AI experts in the upstream llama.cpp community
- the last step is code reconstruction via complex C++ encapsulation for a real project or specified need(this is not necessary step)

**our implementation is a concise implementation and focus on the final mission "how to utilize the Hexagon NPU maximally", our goal is to make every domain programmers can understand codes and technical details quickly** (that's the reason we call this a concise open source <b>reference</b> implementation). we think this will be very helpful to the llama.cpp community.


btw, it's great that Qualcomm's QTI/QuIC can submit an official PR of ggml-qnn's implementation to the upstream llama.cpp which similar to what Intel/Huawei/AMD/Moore Threads did in the upstream llama.cpp community.

## Highlight

our implementation of ggml-qnn <b>might be the first open-source implementation of ggml-qnn in the llama.cpp community</b>（whole story can be found at [here](https://github.com/zhouwg/kantv/issues/246)) , any programmers/developers/experts/device-ai tech enthusiast interested in ggml-qnn can contribute ideas or codes here, all we did here would be seen in the upstream llama.cpp community, thanks for your help. 


## Team member

@zhouwg:

- a former experienced system software programmer of Android&Linux, but has very limited knowledge about hardcore AI tech, trying to keep up with the times by learning hardcore AI tech through the concise and great ggml/llama.cpp.

consultant：
- a domain(non-AI) tech expert from China's top IT company whom joined on 02/15/2025

@FranzKafkaYu:

- a very young experienced programmer whom has proven-record and broad tech skillsets and joined on 02/22/2025

any programmers/developers/experts/device-AI tech enthusiast interested in this topic(ggml-qnn) can [drop comments here](https://github.com/kantv-ai/ggml-qnn/discussions), then we'll send collaborate invitation to you or you can submit PR to this forked llama.cpp project directly which similar to [this PR](https://github.com/kantv-ai/llama.cpp/pull/1).

all our development activities here are volunteer activities, **no KPI, no timeline**, no intention to be involved in meaningless competition because **excessive involution** can be seen everywhere in China, we are here just for fun. so no intention to cooperation with us and hard-forking our implementation and then <b>code reconstruction through complicated C++ encapsulation</b> is greatly welcomed because we sincerely respect the freedom of everyone in llama.cpp community and we agree that's also the GGML way: <b>try crazy ideas, build wild demos, and push the edge of what’s possible.</b>


<!--
- one is from XiDian University whom is very busy
- one is from China's top IT company(generally speaking, we call them as IT factory in China) whom is very busy
-->



## How to setup dev envs on a Linux machine

Ubuntu 20.04,22.04 is validated and recommended, other Linux distributions might be also ok.

the dev activity in this project can be done in pure command line without any IDE, so <b>setup dev envs is very simple</b>:

- download and install Qualcomm QNN SDK accordingly from https://www.qualcomm.com/developer/software/qualcomm-ai-engine-direct-sdk
- utilize our self-made script build-run-android.sh to download Android SDK automatically(pls see below section)

## How to build ggml‐qnn source code for Android and verify ggml-qnn backend 

currently we only focus on Android smartphone which equipped with Qualcomm Snapdragon mobile SoC(such as Snapdragon 8 Gen2, Snapdragon 8 Gen3, Snapdragon 8 Gen4).

```  
  git clone https://github.com/kantv-ai/ggml-qnn
  cd ggml-qnn
  git checkout kantvai-ggmlqnn
  ./scripts/build-run-android.sh build          (it'll setup local build envs automatically and build the entire project)
  ./scripts/build-run-android.sh updateqnnlib   (upload Qualcomm's QNN binary runtime libs to Android phone)
  ./scripts/build-run-android.sh run_llamacli   (running llama-cli on Android pohone)
  ./scripts/build-run-android.sh run_testop     (running test-backend-ops on Android phone)
```

we can find that this backend works fine as expected from the log output  of "adb logcat | grep ggml-qnn".
for experienced programmers, we can use "adb logcat | grep ggml-qnn" to help troubleshooting work.


## How to build ggml‐qnn source code for Snapdragon based WoA(Windows on ARM) device

TBD(I have nothing knowledge about Windows programming and there already a Windows Port in a forked llama.cpp project)



## Status
02/2025
  - thanks to the huge changes in the software architecture in the latest upstream llama.cpp (especially the introduction and maturation of the "backend scheduler" feature), <b>data path</b> of ggml-qnn backend works **pretty good** as expected with whisper.cpp and llama.cpp and the official command line tool "test-backend-ops" & "llama-cli" has <b>verified</b> on Xiaomi14(Qualcomm Snapdragon 8 Gen3 equipped Android phone), also verified with a standard Android APP with ASR inference via whisper.cpp and LLM inference via llama.cpp.
  - refine the original implementation
  - troubleshooting NPU RPC feature([PoC has done in project KanTV](https://github.com/zhouwg/kantv/blob/ggml-qnn-quantize/core/ggml/llamacpp/ggml-qnn.cpp#L2193) on 04/2024)
    - enabled in [a special branch](https://github.com/kantv-ai/llama.cpp/tree/kantvai-ggmlqnn-npurpc), but there are some unknown issues
  - the existing implementation is a functional implementation and can be a PR to upstream llama.cpp community<!--, hope a well-known tech expert or tech leader or regular employee from China/US/EU's top IT company(such as Qualcomm, NVIDIA, Intel, IBM, ARM, Redhat, Huawei, Xiaomi...)can help us to submit this PR. currently I'm an independent programmer with @gmail.com-->

04/2024
 - <a href="https://github.com/zhouwg/kantv/issues/121">PoC:add QNN backend for Qualcomm mobile SoC</a>
 - Support OPs
    - GGML_OP_ADD: this is a simple skeleton, we will try to overcome all relevant technical issues with this specified op. then we can expand other ggml ops according to expertise. this is why we <b>repeatedly emphasize "putting the main logic in one source file (ggml-qnn.cpp) before code  reconstruction</b> through complex C++ encapsulation".
    - GGML_OP_MUL: similar to GGML_OP_ADD
    - GGML_OP_MUL_MAT: this is a complicated skeleton, can expand to other ops accordingly


## Acknowledgement

our implementation of ggml-qnn is mainly porting from <a href="https://github.com/pytorch/executorch/tree/main/backends/qualcomm">executorch</a>(the QNN backend's implementation in executorch comes from <b><a href="https://www.qualcomm.com/">Qualcomm</a></b>), especially got [**breakthrough** help from chiwwang@Qualcomm Technologies Inc](https://github.com/zhouwg/kantv/issues/121#issuecomment-2036126962). we also got a meaningful help from <a href="https://github.com/XiaoMi/StableDiffusionOnDevice">XiaoMi-StableDiffusionOnDevice</a>.

we heavily depend on the great <a href="https://github.com/ggerganov/llama.cpp/">llama.cpp</a> & FFmpeg and thanks for their exceptional contributions sincerely.