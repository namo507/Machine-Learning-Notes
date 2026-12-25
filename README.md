# Machine learning notes from estimation to attention

**[Read the 26-page PDF](ml_notes.pdf)** · [Browse the chapter sources](tex/) · [Original notes by dhk628](https://github.com/dhk628/Machine-Learning-Notes)

How much of a language model needs to change when it learns a new task? This fork of dhk628’s study notes offers a short route from the mechanics of attention to the parameter counts behind low-rank adaptation. The notes synthesize existing work. The bibliography at the end of the PDF points to the original sources.

## Follow one weight matrix

```mermaid
flowchart TD
    A["Sequence of tokens"] --> B["Context from attention"]
    B --> C["Transformer projections"]
    C --> D["Freeze the base weights"]
    D --> E["Train a low-rank update"]
```

Start with the encoder and decoder in [Natural language processing](tex/nlp.tex). Attention lets the decoder draw on different source positions at each step. Next, follow the query, key and value projections in [Transformers](tex/transformers.tex). Each projection has a weight matrix. The [fine-tuning chapter](tex/finetuning.tex) asks what happens when we keep that matrix fixed and train two smaller factors.

For a concrete scale check, take one **1,024 × 1,024** projection. Updating every weight means training 1,048,576 parameters. A rank-8 LoRA update uses a 1,024 × 8 matrix and an 8 × 1,024 matrix, or **16,384 trainable parameters**. That is 1/64 of the original count for this projection. The frozen matrix still occupies memory, which motivates the chapter’s discussion of QLoRA and quantization.

## Other ways into the notes

| Question | Chapter |
| --- | --- |
| How do estimators behave as a sample grows? | [Statistics](tex/stat.tex) covers convergence, estimation, tests and Bayesian inference. |
| Why does least squares have a geometric interpretation? | [Linear regression](tex/linreg.tex) connects residuals to projection onto the column space of a design matrix. |
| Where does attention become expensive? | [Transformers](tex/transformers.tex) works through sequence length, grouped queries and sparse attention. |
| How can a signal be represented by its frequencies? | [Fourier transform](tex/fourier.tex) introduces the continuous and discrete settings. |

## Reading the source

[The main LaTeX file](ml_notes.tex) sets the chapter order, imports [shared notation](sty/main_macros.tex) and loads [figures](img/). The bibliography source under `bib/` is excluded by [the ignore rules](.gitignore). Use the compiled PDF for the complete reference list. Rebuilding the citations requires that separate bibliography.
