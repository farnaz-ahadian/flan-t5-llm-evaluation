# LLM Evaluation Mini-Report – FLAN-T5

## 1. Goal
The goal of this mini-report is to evaluate the behavior of the FLAN-T5 model
under different prompts and generation parameters, with a focus on output
quality, repetition, and prompt sensitivity.

---

## 2. Model & Setup
- Model: google/flan-t5-small
- Task: Text generation and explanation
- Environment: Google Colab (CPU)
- Framework: Hugging Face Transformers

---

## 3. Prompt Set
The following prompts were used to test the model’s behavior:

- P1: Explain self-attention in simple terms.
- P2: Summarize self-attention in one academic sentence.
- P3: Explain self-attention for a non-technical audience.

---

## 4. Experiments
Different decoding parameters were tested:

Experiment A
- temperature = 0.2  
- top-k = 50  
- top-p = 0.9  

Experiment B
- temperature = 0.7  
- top-k = 50  
- top-p = 0.9  

---

## 5. Observations
- At low temperature (0.2), the model often produced short or repetitive outputs,
  and in some cases incomplete responses.
- Increasing the temperature improved diversity and fluency, but also increased
  the likelihood of repetition.

---

## 6. Repetition Control
Repetition was reduced by applying top-k and top-p sampling strategies.
This highlights the importance of decoding configuration when using LLMs
in real-world applications.

---

## 7. Conclusion
This evaluation demonstrates that FLAN-T5 is highly sensitive to prompt design
and decoding parameters. Careful tuning is required to achieve stable and
high-quality outputs in production-oriented use cases.
