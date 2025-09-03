# AI Assistant with RAG + Persona Chat

This project started as a simple Retrieval-Augmented Generation (RAG) demo, but it grew into something more personal: a persona-driven chatbot that can carry conversations in the voice and style of a fictional character.  

The goal wasn’t just to build another chatbot — it was to capture a *personality*.  

---

## Why I Built This
I wanted to explore what happens when large language models are grounded not only in external knowledge (RAG) but also in *who they are supposed to be*. Most chatbots are either too generic or too brittle. They can answer questions, but they can’t hold a conversation that feels like it belongs to a character.  

So I set out to experiment with:
- RAG for injecting dynamic context (documents, URLs, etc.)
- Finetuning attempts to mimic a character’s "voice"
- Architectures that balance memory, retrieval, and style

---

## What Didn’t Work
I first tried **LoRA** and **QLoRA** finetuning on small open-source models.  
The idea was to teach the model to *speak like my character* by using dialogue data. But in practice, two big issues came up:  

1. **Data insufficiency** — I didn’t have nearly enough persona-specific data. The model quickly overfit, parroting jargon and unnatural repetitions instead of speaking like a human.  
2. **Model size mismatch** — LoRA and QLoRA shine when you have either a *big enough model* to adapt or a *large enough dataset*. I had neither. The small base models struggled to absorb style instructions without collapsing into noise.  

So while the approach looked promising on paper, in reality it left me with a model that “sounded” broken.  

---

## What Finally Worked
BoB was designed to train persona-based dialogue models from limited personalized data
. Instead of relying purely on persona-heavy datasets (which are expensive and small), it disentangles the problem:

Encoder (BERT E): encodes personas + queries.

Response Decoder (BERT D1): generates candidate responses in an autoregressive way.

Consistency Decoder (BERT D2): checks persona–response consistency, trained with unlikelihood loss on large-scale non-dialogue inference datasets (e.g., SNLI, MNLI).

This means the model learns how to avoid contradictions from abundant entailment/contradiction data, while still being able to speak naturally in dialogue.

In practice, BoB consistently outperformed GPT-2 baselines and other strong methods on PersonaChat (persona-dense) and PersonalDialog (persona-sparse) datasets, especially in consistency metrics

For more detail:
- **BoB Paper:** [BoB: BERT Over BERT for Training Persona-based Dialogue Models from Limited Personalized Data (ACL 2021)](https://arxiv.org/abs/2106.06169)

---

## Main Flow of the Assistant
Here’s how the system runs end-to-end:

1. **User Input** → You type a message into the Streamlit UI.  
2. **Retriever (RAG)** → The system looks into ChromaDB for relevant chunks (from docs, URLs, or persona data).  
3. **BoB Composer** → It merges retrieved snippets with conversation history.  
4. **LLM Generation** → The model (Azure OpenAI / OpenAI API) produces a response conditioned on both knowledge and persona style.  
5. **Emotion Layer** → (Optional) An emotion tagger adds subtle affect to keep the tone consistent.  
6. **Output** → You see a character-grounded, context-aware response.  

---

