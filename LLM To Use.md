
Thanks to [[llama.cpp]], we can use a variety of LLMs in our OS and also quantize them directly using the in-built functions in the library.

I am considering a few LLMs that we can use in the OS:
1. [[Llama 3.2 1B]]
2. [[Deepseek r1 1.5B]]
3. [[Mistral]] (idk haven't thought about it, but it is open source so mentioning it for later)

I propose we use multiple LLMs as well, since the sizes of these models is also not too much and the inference script is the same, we'll just have to bear the model size worth of storage.

r1 1.5B 4 bit was ~1.4GB & Llama 3.2 1B was also similar

We can use Llama to handle system tasks (generating tasks, giving instructions, etc.) and we can use r1 for more reasoning related tasks.

#### Points to Consider
---
- Model inference should be quick, the hardware will already set the latency high, so the model itself should not take more time.
- User must be able to select the model and the quantization, they want to apply to the model.

#### Notes on LLMs
---
- Llama takes lesser time but the results are a little off (they are OKish to handle the system tasks, we only want it to understand what the user is saying and generate the steps for the kernel and other programs to follow).
- r1 gives refined results by thinking but it takes a lot of time.