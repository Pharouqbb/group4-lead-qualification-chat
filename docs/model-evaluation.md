# Phi-4-mini Model Evaluation

## 1. Objective

Evaluate Microsoft's Phi-4-mini-instruct model for the pre-sales lead qualification chatbot.

## 2. Model and environment

| Item | Configuration |
|---|---|
| Model | `microsoft/Phi-4-mini-instruct` |
| Model loading | Built-in Transformers architecture (`trust_remote_code=False`) |
| Quantization | 4-bit NF4 |
| Compute dtype | FP16 |
| Python | 3.13.18 |
| PyTorch | 2.14.1+cu130 |
| Transformers | 5.27.1 |
| Accelerate | 1.16.0 |
| Bitsandbytes | 0.51.0 |
| GPU | NVIDIA Tesla T4 |

## 3. Functional test results

| Test | Result |
|---|---|
| Model loading | Passed |
| Text generation | Passed |
| Pre-sales role understanding | Passed |
| One-question-at-a-time instruction | Passed |
| GPU inference | Passed |

The model successfully generated a response to a customer requesting an online store for a clothing business. In a separate test, it asked one relevant budget question without listing multiple questions.

## 4. Initial performance results

| Metric | Measurement |
|---|---:|
| Initial response generation time | 8.77 seconds |
| GPU memory before generation | 2.70 GB |
| GPU memory after generation | 2.70 GB |
| Peak GPU memory | 2.72 GB |

**Note:** These are initial measurements from a single test on a Colab Tesla T4. They are not a repeated benchmark or a guarantee of hosting performance.

## 5. Compatibility findings

The initial model-loading attempt using `trust_remote_code=True` failed with a `LossKwargs` import error.

A subsequent attempt using the built-in Transformers architecture with `trust_remote_code=False` succeeded. Text generation also succeeded after passing the tokenized inputs as keyword arguments to `model.generate()`.

## 6. Limitations and outstanding work

- Repeat performance measurements to establish a more reliable benchmark.
- Test longer conversations and different customer scenarios.
- Evaluate prompt consistency across multiple turns.
- Confirm whether the model can be hosted within the selected free-tier hosting limits.
- Agree on the model inference interface with the Gradio frontend team.
- Keep model weights and authentication secrets out of the Git repository.

## 7. Conclusion

The initial evaluation demonstrates that Phi-4-mini-instruct can be loaded and used for lead-qualification text generation on a Google Colab Tesla T4 GPU using 4-bit NF4 quantization.

The model passed the initial functional tests, including a one-question-at-a-time instruction test. Further testing is required before confirming production or free-tier hosting feasibility.
