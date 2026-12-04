## IterGen: Iterative structured LLM Generation with Backtracking

<p align="center">
  <img width="400" alt="syncode" src="https://github.com/user-attachments/assets/0845333b-8c54-4887-abd0-b4a7550fb8a6" />
</p>

> **About this fork.** This is the IterGen code used in our MBPP-JS experiments: the `main` branch of [sishen02/itergen](https://github.com/sishen02/itergen) at `9282290`, plus four fixes, one commit each:
>
> 1. `backward()` keeps the prompt when `parse_output_only=False`.
> 2. `_is_valid()` encodes the remainder to bytes before `is_valid_prefix`, as `forward()` already does. Without it, every unfinished string is judged invalid.
> 3. `_is_valid()` accepts an unfinished regular expression that the basic lexer reads as a division.
> 4. `start()` resets `symbol_pos_maps` for each new prompt.
>
> Fixes 1 to 3 are exactly the code of our runs. Fix 4 was applied from outside in our harness, right after `start()`, with the same effect.

IterGen enables precise control of text generation by integrating grammar rules and offering three core functions: `forward`, `backward`, and `view`. These functions allow programs to navigate the generation process with fine-grained control while decoding with Large Language Models (LLMs).

## Key Features

1. **Grammar-Aware Decoding**  
   Define custom grammars to structure generation using terminal and non-terminal symbols. IterGen is built on top of [SynCode](https://github.com/uiuc-focal-lab/syncode), a grammar-constrained generation framework.

2. **Forward Generation**  
   The `forward` function generates content up to a specified count of grammar symbols (e.g., sentences, words) or until meeting stopping conditions such as EOS tokens or a maximum token limit. Each call supports customized decoding parameters like temperature and sampling methods.

3. **Backtracking Support**  
   The `backward` function removes generated content by a specified count of grammar symbols, allowing corrections and refinements in real time.

4. **Output Inspection**  
   The `view` function retrieves parts of the generated text corresponding to specific grammar symbols, enabling validation or further analysis.

---
### Python Installation and Usage Instructions
Simply install SynCode via PyPi using the following command:
``` bash
pip install git+https://github.com/structuredllm/itergen.git
```


## Example: Using IterGen 

```python
from itergen.main import IterGen

# Define the grammar
grammar = """
paragraph: sentence+
sentence: word+ sentence_end
word: /[a-zA-Z0-9]+/ | other_punctuations
sentence_end: "." | "!" | "?"
other_punctuations: "," | ";" | ":" | "'" | "\""
%ignore " "
"""

# Initialize IterGen with the grammar and a model with Hugging Face model ID
iter_gen = IterGen(grammar=grammar, model_id="microsoft/Phi-3-mini-128k-instruct")
prompt = "Once upon a time"

# Start generation
iter_gen.start(prompt)

# Generate one sentence
generated_sentence = iter_gen.forward(stop_symbol="sentence", num=1)
print("Generated Sentence:", generated_sentence)

# Backtrack by 2 words
iter_gen.backward("word", num=2)

# Inspect all words in the current generation
current_words = iter_gen.view("word")
print("Current Words:", current_words)
```
