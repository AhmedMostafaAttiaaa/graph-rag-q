# Graph RAG Notebook: Knowledge Graph Builder & Query Engine

> Build, visualize, and query knowledge graphs from PDFs, Markdown, and CSV files using Gemini 2.5 Flash for extraction and SentenceTransformers for semantic search. Runs entirely in Google Colab with matplotlib visualization (no iframe/localhost issues).

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

# Quick Start

1. Open in Google Colab
2. Set `GEMINI_API_KEY`
3. Run notebook cells in order
4. Test with the demo pipeline

---

# Features

| Feature | Description |
|---|---|
| Multi-Format Input | Auto-parses `.pdf`, `.md`, `.txt`, `.csv` |
| Gemini-Powered Extraction | Exhaustive entity/relation extraction |
| Open-Source Embeddings | Uses `all-MiniLM-L6-v2` |
| NetworkX Graph Engine | Directed and undirected graphs |
| Matplotlib Visualization | Publication-ready graph rendering |
| Graph RAG Querying | Semantic search + graph traversal |
| Caching & Retry Logic | Handles API limits gracefully |
| Mock Mode | Test without API quota |
| Highly Configurable | Tune chunking and traversal |

---

# Requirements

## Dependencies

```bash
google-generativeai
networkx
sentence-transformers
pyvis
pypdf
pandas
tqdm
markdown
matplotlib
```

## API Key

- Gemini API from Google AI Studio
- Default model: `gemini-2.5-flash`

## Hardware

- Runs on Colab Free Tier
- GPU optional

---

# Notebook Architecture

| Cell | Purpose |
|---|---|
| 1 | Install dependencies |
| 2 | Configuration |
| 3 | Load & chunk documents |
| 4 | Gemini extraction |
| 5 | Build graph & embeddings |
| 6 | Visualization |
| 7 | Graph RAG querying |
| 8 | Demo runner |

---

# Configuration

## API & Model

```python
API_KEY = userdata.get('GEMINI_API_KEY') or "YOUR_KEY_HERE"
MODEL_NAME = "gemini-2.5-flash"

EMBEDDER = SentenceTransformer(
    'all-MiniLM-L6-v2'
)

DATA_DIR = "/content/data"
```

## Chunking

```python
chunk_size = 400
overlap = 50
```

## Visualization

```python
visualize_graph_matplotlib(
    G,
    figsize=(16, 12),
    node_size_factor=300,
    font_size=8,
    layout='spring'
)
```

## Query Tuning

```python
graph_rag_query(
    G,
    query,
    top_k=3,
    max_hops=1
)
```

## Mock Mode

```python
MOCK_MODE = True
```

---

# Usage Examples

## Build Graph

```python
docs = load_documents("/content/data")

chunks = [
    c
    for doc in docs
    for c in chunk_text(doc)
]

G = build_graph(chunks)

visualize_graph_matplotlib(G)
```

## Query Graph

```python
answer, ctx = graph_rag_query(
    G,
    "Who founded NovaMind AI?",
    top_k=2,
    max_hops=1
)
```

```python
answer, ctx = graph_rag_query(
    G,
    "Which universities collaborate with NovaMind?",
    top_k=3,
    max_hops=2
)
```

```python
answer, ctx = graph_rag_query(
    G,
    "What frameworks power CortexNet?",
    top_k=2
)
```

## Export Graph

```python
import networkx as nx

nx.write_json(
    G,
    "knowledge_graph.json"
)
```

```python
import matplotlib.pyplot as plt

plt.savefig(
    "knowledge_graph.png",
    dpi=300,
    bbox_inches="tight"
)
```

---

# Advanced Customization

## Add DOCX Support

```python
elif ext == ".docx":

    from docx import Document

    doc = Document(f)

    texts.append(
        "\n".join(
            [p.text for p in doc.paragraphs]
        )
    )
```

## Batch Processing

```python
import time

CALL_INTERVAL = 3.0
last_call = 0

for chunk in tqdm(chunks):

    if (
        not MOCK_MODE
        and time.time() - last_call < CALL_INTERVAL
    ):
        time.sleep(
            CALL_INTERVAL
            - (time.time() - last_call)
        )

    data = extract_graph_data(chunk)

    last_call = time.time()
```

## Neo4j Export

```python
from py2neo import Graph, Node

neo4j = Graph(
    "bolt://localhost:7687",
    auth=("neo4j", "password")
)

for node, data in G.nodes(data=True):

    neo4j.create(
        Node(
            data.get("type", "Entity"),
            name=node,
            **data.get("attributes", {})
        )
    )
```

---

# Troubleshooting

| Issue | Solution |
|---|---|
| 429 Errors | Use `MOCK_MODE=True` |
| Invalid JSON | Use strict prompts |
| Missing Dates | Strengthen extraction rules |
| Cluttered Graph | Filter nodes |
| Query Failure | Increase `max_hops` |
| Rendering Issues | Use `%matplotlib inline` |
| Slow Embeddings | Use smaller embedding model |

## Filter Example

```python
G = G.subgraph([
    n
    for n, d in G.nodes(data=True)
    if d.get("mentions", 0) > 2
])
```

---

# Debug Helpers

## Inspect Graph

```python
print(
    f"Nodes: {G.number_of_nodes()}, "
    f"Edges: {G.number_of_edges()}"
)

for node, data in list(
    G.nodes(data=True)
)[:5]:

    print(
        f"{node} "
        f"[{data.get('type')}] "
        f"{data.get('attributes', {})}"
    )
```

## Check Node

```python
if "mit" in G.nodes():

    print(
        list(G.neighbors("mit"))
    )
```

## Test Extraction

```python
debug_data = extract_graph_data(
    SAMPLE_TEXT[:400]
)

print(
    json.dumps(
        debug_data,
        indent=2
    )
)
```

---

# Contributing

```bash
git checkout -b feature/your-improvement
```

```bash
git commit -m "Add improvement"
```

Open a Pull Request after pushing changes.

---

# License

MIT License

This notebook uses the Gemini API and is subject to Google's Terms of Service.

---

# Acknowledgments

- Google Gemini API
- SentenceTransformers
- NetworkX
- Matplotlib
- Google Colab

---

# Support

- Issues: `https://github.com/yourusername/graph-rag-notebook/issues`
- Discussions: `https://github.com/yourusername/graph-rag-notebook/discussions`
- Email: `your.email@example.com`

---

Built for researchers, developers, and data engineers exploring Graph RAG workflows.
