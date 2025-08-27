# AI Animal Identification RAG

## Project Overview

This project leverages Artificial Intelligence to identify animals, combining the power of AI models with Retrieval Augmented Generation (RAG) to provide accurate and contextual identifications. It's ideal for researchers, wildlife enthusiasts, and anyone interested in identifying animal species from images or data.

## Features

- **Accurate Identification:** Utilizes advanced AI models to recognize various animal species.
- **Retrieval Augmented Generation (RAG):** Provides additional and contextual information about identified animals, enriching the user experience.
- **User-Friendly Interface:** Designed for ease of use, allowing quick and efficient identifications.

## Technologies Used

- **Artificial Intelligence:** Machine learning models for image recognition.
- **Natural Language Processing (NLP):** For the retrieval and generation of contextual information.
- **Langchain:** A framework for developing applications powered by language models.
- **OpenAI:** For accessing powerful language models.
- **Pydantic:** For data validation and settings management.
- **Python:** Main programming language.

## How to Use

To get started with this project, follow these steps:

### 1. Clone the Repository

```bash
git clone https://github.com/DiegoCAntunes/AI-Animal-Identification-RAG.git
cd AI-Animal-Identification-RAG
```

### 2. Install Dependencies

It is recommended to use a virtual environment.

```bash
python -m venv venv
source venv/bin/activate  # On Windows use `venv\Scripts\activate`
pip install -r requirements.txt
```

### 3. Set Up API Keys

This project may require API keys for services like OpenAI. Create a `.env` file in the root directory of the project and add your API keys:

```
OPENAI_API_KEY="your_openai_api_key_here"
```

### 4. Run the Application
