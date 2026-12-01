# Kyro: a local decider that knows when it is unsure

Kyro takes the clear cases on its own and hands the uncertain ones to a person. It runs on a laptop, with no data leaving the machine.

![Kyro test page](docs/kyro.png)

## The problem
Small companies want agents that route requests, flag customers at risk and recognise sensitive data. But an agent that always decides is confidently wrong, and a wrong decision taken alone costs more than a doubt.

## How it works
- The certain rules live in code. The model gets one semantic judgement at a time, on closed answers, with a probability for each answer and an explicit "I don't know".
- Above a confidence threshold it decides; below, it asks a person, and the person's correction becomes a training example.
- A small open-weight model (about 4B parameters, LoRA fine-tuned, run with llama.cpp) instead of a large cloud model.

## What it has shown so far, with its limits
- First test (01/10/2026), 12 synthetic cases, threshold 0.80: 8 decisions taken alone, 7 of them correct; 2 errors stopped and handed to a person; 1 confident error passed. About 0.09 s per decision on a GTX 1050. Twelve decisions are a signal, not a benchmark, and the probabilities are not calibrated.
- Trained by hand on 186 decisions, one at a time.
- On 138 cases where two models disagreed, the small local model picked the same main topic I picked 76% of the time, the large cloud model 64%. One judge (me), not blind.

## What it does not do
It does not write text: it chooses among closed answers. It does not decide below the threshold. It does not send data off the machine.

## Where it is used
Inside [Epokismo](https://github.com/apassannante/epokismo), to classify news articles. Project page: https://nervio-progetti.pages.dev/progetti/kyro/

---
The source code is private. If you want to know more, write to me: [LinkedIn](https://www.linkedin.com/in/alessiopassannante).

Alessio Passannante · [github.com/apassannante](https://github.com/apassannante)
