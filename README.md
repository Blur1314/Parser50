### Parser (`README.md`)

```markdown
# Welcome to Parser50 👋

The **Parser** project is a natural language processing challenge from Harvard's **CS50's Introduction to Artificial Intelligence with Python** that analyzes English sentence structure using context-free grammars (CFGs) and `nltk`. Given an input sentence, the program normalizes tokens, constructs valid syntax parse trees (`nltk.Tree`), and extracts top-level noun phrase chunks (`NP`). It bridges rule-based formal grammar definitions with practical tree traversal for syntactic chunk extraction.

## ✨ Key Features

- **Sentence Preprocessing (`preprocess`):** Tokenizes raw text with `nltk.word_tokenize`, converts tokens to lowercase, and filters out tokens that contain no alphabetic characters.
- **Context-Free Grammar (`NONTERMINALS` & `TERMINALS`):** Defines syntactic production rules and lexical categories to parse test sentences cleanly while keeping ungrammatical structures rejected.
- **Top-Level Noun Phrase Chunking (`np_chunk`):** Walks syntax trees to collect `NP` subtrees that do not themselves contain nested `NP` subtrees inside them.
- **File & Interactive Input Modes:** Parses sentences passed via `.txt` files or typed directly into the interactive prompt, displaying both parse trees and extracted noun phrases.

## 📁 Project Structure

```text
parser/
├── sentences/          # Sample English sentences (.txt) for testing
├── parser.py           # CFG rules, preprocessing, parsing, and NP chunk logic
├── requirements.txt    # Python dependencies (nltk)
└── README.md           # Project overview and usage guide
