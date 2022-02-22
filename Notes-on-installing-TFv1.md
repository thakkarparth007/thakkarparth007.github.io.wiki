Tensorflow v1 is still in some papers (e.g., Google's seq2seq repo uses it), so it has to be set up. Steps to install it:

1. Install version 1.15 from pip (`pip install tensorflow==1.15`).
2. That's good enough if you don't want GPU support.
3. If you want GPU support, and are okay with cuda 10, then run `pip install tensorflow-gpu==1.15`.
4. If you instead want CUDA 11+, then install nvidia-tensorflow. See this: https://developer.nvidia.com/blog/accelerating-tensorflow-on-a100-gpus/