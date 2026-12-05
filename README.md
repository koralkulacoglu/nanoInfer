# nanoInfer

Learning LLM inference by building it from scratch

![race](assets/race.gif)

## Plan
- [x] Build a small transformer and train it
- [ ] Look into optimizations
  - [x] KV cache
  - [x] Speculative decoding
  - [ ] Batching
  - [ ] Quantization
- [ ] Look into serving

## Structure
- `notebooks/`: Notebooks I use to learn and test stuff
- `data/`: The dataset, not committed
- `out/`: Saved model weights, not committed
- `assets/`: Images for the readme

## Setup
```
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
mkdir -p data && curl -o data/input.txt https://raw.githubusercontent.com/karpathy/char-rnn/master/data/tinyshakespeare/input.txt
```

## Resources
Stuff I used to learn along the way
- [3Blue1Brown's neural network videos](https://www.3blue1brown.com/topics/neural-networks)
- [Karpathy's Let's build GPT video](https://www.youtube.com/watch?v=kCc8FmEb1nY)
- [Sebastian Raschka's KV cache article](https://sebastianraschka.com/blog/2025/coding-the-kv-cache-in-llms.html)
- [Jay Mody's Speculative Sampling blog](https://jaykmody.com/blog/speculative-sampling)
- [Fast Inference from Transformers via Speculative Decoding paper](https://arxiv.org/abs/2211.17192)
