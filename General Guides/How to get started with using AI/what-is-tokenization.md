# What is tokenization?

A [model](what-is-an-llm.md) does not read your message as whole words. It reads it as tokens, small chunks of characters produced by a tokenizer. Tokenization is the step that turns your text into those chunks before the model processes it.

## One mental model

Think of a tokenizer as a pair of scissors guided by a fixed dictionary of common fragments. It scans your text left to right and cuts it into the longest fragments it recognizes. Each fragment is one token. The dictionary is fixed when the model is built, so the same string always cuts the same way for that model.

## A concrete example

Take the word "tokenization." A tokenizer might cut it into two tokens: "token" and "ization." The word "hello" might stay as one token, "hello." A leading space often attaches to the next word, so " hello" can be its own token. Punctuation sometimes attaches to a word and sometimes stands alone. Two different models can cut the same sentence into different tokens, because each model ships its own dictionary.

## Why word boundaries are not token boundaries

Tokens are not words. A long or rare word can split into several tokens, and a common phrase can fuse into one. "unbelievable" might become "un," "believ," and "able." A frequent two-word phrase might become a single token. This is why a model can spell common short words well but stumble on letter counts in longer words: it never saw the letters as separate units, only the chunks.

## Why it matters in practice

- Pricing and limits are counted in tokens, not words. A sentence in English and the same sentence in another language can cost different numbers of tokens.
- Non-English text often needs more tokens per meaning, because the dictionary was built mainly from English. This raises cost and fills the [context window](what-is-a-context-window.md) faster.
- Spelling and character tasks are unreliable. Asking a model to count the letter "r" in "strawberry" fails for many models, because "strawberry" arrives as a few chunks rather than eight letters.
- Code, numbers, and punctuation each follow their own cutting rules, so output length is hard to predict from word count alone.

## Common misconceptions

A token is not a word and not a character. It is a chunk chosen by the tokenizer's dictionary. Token counts also do not transfer between models. A text that costs 100 tokens in one model might cost 130 in another.

## Do this

- Open the OpenAI tokenizer at https://platform.openai.com/tokenizer and paste a sentence you use often. Note how many tokens it produces and where it splits.
- Open https://tiktokenizer.vercel.app and compare the same sentence across two different tokenizers. Watch the split points change.
- Open the tokenizer playground at https://huggingface.co/spaces/Xenova/the-tokenizer-playground and paste a sentence in English plus the same idea in another language. Compare token counts.
- Tool-agnostic task: paste one paragraph into any tokenizer, then ask whatever [LLM](what-is-an-llm.md) you use to count the letter "e" in that paragraph. Compare the model's answer with a manual count. The gap shows the difference between tokens and characters.

## Where to next

Read [What is a context window?](what-is-a-context-window.md) to see how token counts set the size of what a model can hold at once. Read [What is prompting?](what-is-prompting.md) to learn how to write text that uses tokens well.