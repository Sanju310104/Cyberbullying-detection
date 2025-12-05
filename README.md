About the Project

- Cleans and preprocesses tweets (lowercasing, removing mentions, links, punctuation).  
- Tokenizes and pads sequences for LSTM input.  
- Trains an LSTM model to classify tweets into cyberbullying categories.  
- Provides a Gradio interface to test tweets interactively.  
- Saves the model, tokenizer, and label encoder for reuse.

How to Use

1. Clone the repo:
```bash
git clone https://github.com/Sanju310104/Cyberbullying-detection.git
cd cyberbullying-detection
````

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Open and run `cyberbullying_detection.ipynb` in Colab or Jupyter.

4. Launch the Gradio app inside the notebook:

```python
iface.launch(share=True)
```

* Type a tweet and see the prediction.
* Shareable public link is generated automatically.
