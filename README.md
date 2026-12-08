# CS50 AI — Parser

A natural language parser built in Python with `nltk` as part of Harvard's **CS50's Introduction to Artificial Intelligence with Python**. Given an English sentence, it preprocesses the tokens, builds syntax parse trees using a context-free grammar (CFG), and extracts top-level noun phrase chunks (`NP`).

## Overview

`parser.py` takes a sentence—either from standard input or from a text file in `sentences/`—tokenizes and normalizes it, parses it with `nltk.ChartParser` using `NONTERMINALS` and `TERMINALS`, prints the resulting parse tree(s), and outputs the extracted noun phrase chunks.

### Key Features
- **Text Preprocessing (`preprocess`):** Tokenizes sentences via `nltk.word_tokenize`, lowercases words, and filters out tokens containing no alphabetic characters.
- **Context-Free Grammar (`NONTERMINALS` & `TERMINALS`):** Expands syntactic structures beyond basic `S -> N V` to parse the project's test sentences while avoiding over-generation of ungrammatical inputs.
- **Noun Phrase Chunking (`np_chunk`):** Traverses `nltk.Tree` syntax trees to return `NP` subtrees that do not themselves contain nested `NP` subtrees.

## Project Structure

parser/
├── sentences/          # Sample English sentences (.txt) for testing the parser
├── parser.py           # CFG rules, preprocessing, parsing, and NP chunk extraction
├── requirements.txt    # Python dependencies (nltk)
└── README.md           # Project documentation
