NASA AI Assistant

An AI-powered assistant that answers questions about space using NASA information, Retrieval-Augmented Generation (RAG), semantic search, and the Qwen 2.5 language model.

Project Overview

NASA AI Assistant is a Python-based AI project designed to help users explore space and understand astronomical topics through natural-language conversations.

It collects information from NASA sources, processes the content, retrieves relevant information using semantic search, and generates answers using an AI language model.

Features

- Ask questions about space in natural language.
- Collect information from NASA sources.
- Clean and process NASA data.
- Split information into smaller text chunks.
- Generate embeddings using Sentence Transformers.
- Retrieve relevant information through semantic search.
- Generate answers using Qwen 2.5.
- Interactive question-and-answer chatbot.

Technologies Used

- Python
- Google Colab
- NASA APIs
- PyTorch
- Sentence Transformers
- Hugging Face Transformers
- Qwen 2.5 (1.5B Instruct)
- BeautifulSoup
- Retrieval-Augmented Generation (RAG)

How It Works

1. Data Collection: Collects space-related information from NASA sources.
2. Data Cleaning: Cleans and prepares the collected information.
3. Chunking: Splits documents into smaller text sections.
4. Embeddings: Converts text into numerical vectors using Sentence Transformers.
5. Semantic Search: Retrieves information relevant to the user's question.
6. AI Generation: Qwen 2.5 generates an answer using the retrieved NASA information.
7. Chat Interface: Users can ask questions and receive AI-generated answers.

Architecture

NASA Data → Data Cleaning → Text Chunking → Embeddings → Semantic Search → Qwen 2.5 → AI Answer

How to Run

1. Open the project notebook in Google Colab.
2. Install the required Python libraries.
3. Run the notebook cells in order.
4. Wait for the AI model to load.
5. Start asking questions about space.

Example Questions

- What is a black hole?
- What is the James Webb Space Telescope?
- How are stars formed?
- What are galaxies?
- What is a nebula?

Project Goal

The goal of this project is to explore how Artificial Intelligence, Natural Language Processing, and Retrieval-Augmented Generation can be combined to build an educational space-information assistant.

Author

Created as an AI and Machine Learning learning project.

Future Improvements

- Add a graphical chatbot interface using Gradio.
- Improve answer accuracy and source citations.
- Expand the NASA information database.
- Add image question-answering capabilities.

---

⭐ If you find this project interesting, feel free to explore the repository!

Built with curiosity about space and Artificial Intelligence. 🚀
