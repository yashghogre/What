**B**idirectional **E**ncoder **R**epresentations from **T**ransformers

> [!info] This follows the [[Attention is all you need]] paper

BERT is used for many tasks like question-answering, sentiment analysis, etc.
For example, in question-answering section, user can provide a context (a paragraph) and a question based on that context and the model will go through the context and answer the question.

In case of sentiment analysis, the model can be pre-trained and fine-tuned on certain data and it can be later asked to predict the sentiment of the sentence. 

Instead of following the left-to-right approach followed by the original transformer paper, it follows the bidirectional approach that reads the entire input sequence at once and considers both left and right context for every word allowing model to understand relationships between all words in a sentence simultaneously. Therefore, it uses only the encoder block from the transformer and not the decoder block, since decoder block does not take into account the future tokens of the sequence and only focuses on the current and the previous tokens.

This allows the model to correctly distinguish the meaning of words which could have different meaning in different sentences. (eg. bank -> place to keep money, river bank).

- Two steps in the framework -> pre-training & fine-tuning
- Model is first pretrained on unlabeled data and then it is finetuned on labeled data

### Model Architecture

- Transformer architecture with 12 layers, 12 attention heads, 768 hidden dimensions.
- We take the input ->  pass it through embeddings -> then through transformer encoder layers -> Feed-Forward Network (768 -> 3072 -> 768) with GELU activation -> Residual Connections & Layer Normalization -> NSP Classifier -> MLM Classifier

### Input/Output Representations

- WordPiece embeddings used -> 30k token vocabulary
- It can accept both single sentence or pair of sentences
- First token of each sequence is `[CLS]` token
- Multiple sentences are packed as a single sequence but each sentence have a `[SEP]` token between for differentiation and they have added a learned embedding to every token to determine whether it belongs to 1st sentence or second (Not sure about this second idea, have to research it).

In total, there are 3 types of embeddings in BERT
1. Token Embeddings -> number for each word -> token
2. Position Embeddings -> determine the position of each token in the sequence
3. Segment Embeddings -> determine whether the sentence belong to sentence A or sentence B.

So for input like:
```
[CLS] I laid on the couch [SEP] I then slept [SEP]
```
token and position embedding would be calculated as usual but the segment embedding would be calculated as follows:

Embedding A -> `[CLS] I laid on the couch [SEP]`
Embedding B -> `I then slept [SEP]`

Segment Embedding is not a hard coded value but it is a learnable parameter.

### Pre-Training BERT

#### MLM
It uses masking mechanism which is referred to as 'MLM (Masked Language Modelling)' in the original paper.
- Masks 15% of the tokens (replace original tokens with `[MASK]` token for the model to train)
	The sequence then becomes
	```
	[CLS] I slept on the couch [SEP] I then [MASK] [SEP]
	```
- The model then tries to predict this masked token from the sequence.

This poses another problem since the model can't find `[MASK]` token during fine-tuning phase.
So, to tackle this, when a token is chosen to replace, it is replaced with `[MASK]` 80% of the time, a random token 10% of the time and the original token 10% of the time.

#### NSP
Next Sentence Prediction is also used to train the models. This is done to make the model learn that sentence B follows sentence A.
- `[ISNEXT]` token is added between sentence A and B 
- `[NOTNEXT]` token is added between sentence A and a random sentence is added after that.
This is done to make the model learn about the sequences of the sentences.

### Fine-Tuning BERT

Fine-Tuning is easier and cheaper than pre-training. Just feed the sentence pair in the model for fine-tuning. They can be -
- Question-answer pair
- Sentence pair in paraphrasing
- hypothesis-premise
etc.