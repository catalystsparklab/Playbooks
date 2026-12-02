# What is training and inference?

Training is the process that sets a model's numbers. Inference is running that fixed model to produce an answer. The two happen at different times, and only training changes what the model knows.

## Why it matters

A model cannot learn new facts during a conversation. Everything it knows was fixed during training, and the cutoff date of that training is its knowledge cutoff. When you talk to an [LLM](what-is-an-llm.md), you are running inference, not training. The model does not remember your conversation as a fact; it only reads the text in front of it.

## The mental model

Think of a student who has finished reading a textbook and now sits an exam. Training is the months of reading and note-taking that build knowledge. Inference is the exam itself, where the student uses what is already in their head to answer questions. The student does not learn new chapters during the exam.

## A concrete example

A team trains a model by feeding it billions of words from books, websites, and code. The process adjusts the model's parameters, its internal numbers, until the model predicts the next word well. Once training ends, the parameters are frozen. When you type a question into a chat box, the model runs inference: it takes your text plus its frozen parameters and generates a reply. If a news event happened after training ended, the model has no way to know about it unless the event appears in the conversation text.

## Common misconceptions

- "The model learns from my conversation." It does not. Your messages are input for inference, not training data. The model may appear to learn, but it is only using the text you gave it within the current [context window](what-is-a-context-window.md).
- "Inference updates the model." Inference produces output. It does not change parameters.
- "Training and inference use the same hardware." They are different jobs. Training needs far more compute and memory than inference.

## Do this

- Open Google Teachable Machine at https://teachablemachine.withgoogle.com/ and train an image classifier on two or three objects from your desk. Watch the training step adjust the model, then switch to the preview and classify new images. That preview is inference.
- Open the TensorFlow Playground at https://playground.tensorflow.org/ and change the training data or the network shape, then press play. Observe how the decision boundary changes only while training runs, and how the trained model then classifies points.
- Pick a topic from this year that a general [LLM](what-is-an-llm.md) would not know about. Ask the model about it in a normal chat. Then paste a short article about the topic into the chat and ask again. Compare the two answers and note that the model only "knew" the topic once the text was in the conversation, because inference reads what is in front of it.

## Where to next

- [What is an LLM?](what-is-an-llm.md)
- [What is tokenization?](what-is-tokenization.md)
- [What is a context window?](what-is-a-context-window.md)
- [What is prompting?](what-is-prompting.md)