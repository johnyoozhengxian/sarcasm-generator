# Sarcasm Generator

An interactive web application that rewrites normal headlines into sarcastic ones using a fine-tuned T5 (Text-to-Text Transformer) model.

## Overview

This project allows users to input a standard headline and receive a sarcastic rewrite, preserving the original meaning while applying exaggerated or ironic phrasing.

## Features

- Generates sarcastic headlines from user input  
- Built using a fine-tuned T5 transformer model  
- Simple and interactive web interface using Gradio  

## How to Run

1. Install dependencies:

```bash
pip install -r requirements.txt
```

2. Run the application:

```bash
python app.py
```

3. Open the local URL shown in the terminal to use the app.

---

## Example

**Input:**

```
Government promises to address housing crisis
```

**Output:**

```
government promises to fix housing crisis in bold move no one asked for
```

---

## Tech Stack

- Python  
- Hugging Face Transformers  
- PyTorch  
- Gradio