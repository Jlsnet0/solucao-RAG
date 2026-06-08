# Chat LGPD com RAG

## Descrição

Projeto desenvolvido para a disciplina de Análise e Desenvolvimento de Sistemas (ADS).

O sistema implementa uma solução de RAG (Retrieval-Augmented Generation) para auxiliar equipes Jurídica e de SAC em um cenário de vazamento de dados de clientes.

O chatbot consulta documentos relacionados à LGPD e fornece respostas fundamentadas apenas nas informações presentes na base documental.

---

## Cenário

Uma empresa de varejo e e-commerce sofreu um vazamento de dados de clientes.

O chatbot foi desenvolvido para auxiliar:

* Equipe Jurídica
* Equipe de SAC

na consulta de:

* Procedimentos internos
* Políticas de segurança
* Normas da LGPD
* Orientações de comunicação com clientes

---

## Tecnologias Utilizadas

* Python
* Streamlit
* LangChain
* ChromaDB
* Ollama
* Llama 3
* Sentence Transformers

---

## Arquitetura

PDF (LGPD)
→
Chunking
→
Embeddings
→
ChromaDB
→
Busca Semântica
→
Llama 3
→
Resposta ao Usuário

---

## Instalação

Clone o repositório:

```bash
git clone [<url-do-repositorio>](https://github.com/Jlsnet0/solucao-RAG.git)
```

Acesse a pasta:

```bash
cd nome-do-projeto
```

Crie um ambiente virtual:

```bash
python -m venv venv
```

Ative o ambiente:

Windows:

```bash
venv\Scripts\activate
```

Linux/Mac:

```bash
source venv/bin/activate
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

---

## Instalação do Ollama

Instale o Ollama:

https://ollama.com

Baixe o modelo:

```bash
ollama pull llama3
```

Verifique se o Ollama está executando:

```bash
ollama list
```

---

## Executando o Projeto

Inicie a aplicação:

```bash
streamlit run app.py
```

## Segurança

O projeto possui mecanismos básicos para reduzir:

* Alucinações do modelo
* Prompt Injection
* Respostas fora do contexto documental

As respostas são geradas exclusivamente a partir dos documentos recuperados pela busca vetorial.

---

## Autor

Projeto acadêmico desenvolvido para a disciplina de ADS.
