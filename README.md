# Mini Aplicação de RAG com HuggingFace

Este repositório contém a atividade de construção de uma pequena aplicação de
**RAG (Retrieval Augmented Generation)** utilizando a biblioteca **HuggingFace**
em Python.

## Conteúdo

- `rag_huggingface_joao_8129346.ipynb`: notebook com o passo a passo da solução,
  incluindo:
  - criação de uma base de conhecimento simples;
  - geração de embeddings com `sentence-transformers`;
  - cálculo de similaridade de cosseno;
  - uso de um modelo `google/flan-t5-small` para geração de respostas com contexto;
  - função de RAG que recebe uma pergunta e retorna uma resposta e os documentos relevantes.
- `requirements.txt`: lista de dependências mínimas para executar o notebook.

## Como executar

1. Crie um ambiente virtual (opcional);
2. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. Abra o notebook em um ambiente como **Jupyter** ou **Google Colab** e execute
   as células em ordem.

---

**Aluno:** João Vitor Santos de Paula  
**RA:** 8129346
