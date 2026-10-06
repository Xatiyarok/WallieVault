1. La estructura de directorios que propones
2. Tu decisión:
	- requirements.txt vs pyproject.toml vs ambos
3. Como se va a manejar el virtual environment
4. Propuesta inicial de .gitignore.
5. Una explicacion corta de por qué se diseño el proyecto de esta manera.
		[ ] dónde vivirá el código Python
		[ ] dónde vivirá la configuración
		[ ] dónde persistirá ChromaDB eventualmente
		[ ] dónde vivirán los modelos
		[ ] dónde estarán los tests
		[ ] cómo se administrarán dependencias
		[ ] qué cosas Git debe ignorar
		[ ] por qué WallieVault permanece separado

wallie-rag/
├── app/
│   ├── ingest.py
│   ├── chunker.py
│   ├── embeddings.py
│   ├── retriever.py
│   ├── prompt_builder.py
│   ├── llm.py
│   └── main.py
│
├── config/
│   ├── ingestion.yaml
│   ├── chunking.yaml
│   ├── embeddings.yaml
│   ├── chroma.yaml
│   ├── retrieval.yaml
│   ├── llm.yaml
│   └── app.yaml
│
├── data/
│   └── chroma/
│
├── models/
│
└── tests/