# nanoInfer

Learning LLM inference by building it from scratch

## Plan
1. **GPT from scratch:** build a small GPT following Karpathy's "Let's build GPT" and train it.
2. **Fast generation:** Look into stuff like KV cache, prefill vs. decode, batching, quantization, speculative decoding.
3. **Serving:** learn how production inference servers put these pieces together.

## Setup
```
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdir -p data && curl -o data/input.txt https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt
```
