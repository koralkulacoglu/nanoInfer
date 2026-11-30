# nanoInfer

Learning LLM inference by building it from scratch

## Plan
1. Build a small transformer and train it
2. Look into optimizations like KV cache, batching, quantization, speculative decoding
3. Look into serving

## Structure
- `notebooks/`: Notebooks I use to learn and test stuff
- `data/`: The dataset, not committed
- `out/`: Saved model weights, not committed
- Will add proper Python scripts later once things are working

## Setup
```
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdir -p data && curl -o data/input.txt https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt
```
