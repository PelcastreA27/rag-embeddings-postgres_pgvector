# 🧠 Text Embeddings Generator with PostgreSQL + pgvector

This project demonstrates how to generate **text embeddings** using OpenAI’s `text-embedding-3-small` model and store them in **PostgreSQL** with the **pgvector** extension.  
You can send text via Postman and receive both the generated embedding and its record in the database.

---

## 🚀 Features
- Generate embeddings from any text input using OpenAI API.  
- Store embeddings in PostgreSQL using the `vector` column type (via pgvector).  
- Retrieve the stored embeddings for further processing (e.g., RAG systems).  
- Environment-ready for production and development.

---

## 🧩 Tech Stack
- **Node.js** + **TypeScript**  
- **Express** for REST API  
- **TypeORM** for database management  
- **PostgreSQL** + **pgvector** extension  
- **OpenAI API** (`text-embedding-3-small` model)

---

## 📂 Project Structure
src/
┣ api/
┃ ┣ controllers/
┃ ┣ routes/
┃ ┗ services/
┣ entity/
┃ ┗ embedding.entity.ts
┣ middlewares/
┣ data-source.ts
┣ app.ts
┗ index.ts

## ⚙️ Environment Variables (.env)
Create a `.env` file in the project root with your settings:

## env
OPENAI_API_KEY=your_openai_api_key

HOST_BD=localhost
PORT_BD=5432
USERNAME_BD=postgres
PASSWORD_BD=yourpassword
DATABASE_BD=embeddingsdb
NODE_ENV=development

## Installation
1 Install dependencies
npm install

2️ Create and enable pgvector

In PostgreSQL console:

CREATE EXTENSION vector;

3️ Run migrations
npm run typeorm migration:run

4️ Start the server
npm run dev

## Usage (via Postman)
Endpoint

POST /api/embeddings/generate

Body example:
{
  "text": "¿El pozole es mexicano?"
}

Response example:
{
  "id": 1,
  "text": "¿El pozole es mexicano?",
  "embedding_preview": [-0.0021, 0.0053, -0.0008, 0.0042, 0.0027, ...],
  "message": "Embedding stored successfully."
}

## What are Embeddings?

Embeddings are numerical vector representations of text.
Each vector captures the meaning of a phrase, allowing you to:

Compare semantic similarity between texts.

Power search and recommendation systems.

Form the foundation of RAG (Retrieval-Augmented Generation) chatbots.

##  Author

Developed with ❤️ by Anselmo Pelcastre
Passionate about backend development, data, and currently an apprentice in AI integration.

## Next Step

In the next phase, we’ll:

Store embeddings from PDFs.

Build a chatbot with RAG that answers questions using your stored data.