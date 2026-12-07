# Individual Project

This is my individual project, which focuses on using the open-source Transformer provided by Hugging Face, which is directly built off of OpenAI's GPT-2 model and written in PyTorch. The architecture itself was designed by OpenAI, but instead of using GPT-2's pre-trained weights, I built smaller versions of the model with my own settings and trained each one from scratch, allowing me to make my own custom miniature Transformer.

The goal of the project is to train these miniature models to predict the next word in Shakespeare's plays, and compare how different settings affect how well they learn.

## Datasets
* **Tiny Shakespeare:** The Shakespeare dataset suggested in the project handout. This is the main dataset the models are trained on.
* **fastText (Meta):** I also wanted to find a way to incorporate Meta's fastText word vectors, which I've become comfortable with from my own custom Discord bot that uses them for daily games like Contexto. In this project, the fastText vectors are used as the starting word embeddings for one of the experiments, instead of starting with random values.

## Experiments
| Experiment | Heads | Layers | Embeddings |
|---|---|---|---|
| 1 | 1 | 2 | Random |
| 2 | 4 | 2 | Random |
| 3 | 4 | 4 | Random |
| 4 | 4 | 2 | fastText |

## Results
| Experiment | Best Validation Loss |
|---|---|
| 1: 1 head | 4.524 |
| 2: 4 heads | 4.524 |
| 3: 4 layers | 4.464 |
| 4: fastText | 4.465 |

Multi-head attention made no difference at this size, adding layers helped slightly, and the fastText embeddings helped just as much without adding any extra parameters. All models started to overfit after around 1,000–1,500 training steps.

## Sources
* Hugging Face Transformers: https://github.com/huggingface/transformers
* OpenAI GPT-2: https://github.com/openai/gpt-2
* Tiny Shakespeare: https://github.com/karpathy/char-rnn
* fastText English word vectors: https://fasttext.cc/docs/en/english-vectors.html
