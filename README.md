# Cloud Computing & Databases — Inverted Index & MapReduce

M.Sc. in Computer Science coursework exploring **information retrieval** and distributed text processing fundamentals.

## Contents

| Path | Description |
| :--- | :--- |
| `invertedindex.py` | Builds a word-frequency and per-document inverted index across text files in `archivos_txt/`. |
| `archivos_txt/` | Sample document collections (`libro1.txt`–`libro3.txt`, `texto1.txt`–`texto3.txt`). |
| `indice_libro.txt`, `indice_texto.txt` | Generated inverted index outputs. |
| `hadoop_wordCount_example` | Reference Hadoop MapReduce WordCount job. |

## Usage

```bash
# Build inverted index for libro1.txt..libro3.txt
python invertedindex.py libro

# Build inverted index for texto1.txt..texto3.txt
python invertedindex.py texto
```

## Author

- [Jean Soto](https://jeansoto.me)
