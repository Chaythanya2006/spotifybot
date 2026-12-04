# Spotify Chatbot

## About the Project

A Python-based AI chatbot that answers questions about Spotify using a Retrieval-Augmented Generation (RAG) approach. The chatbot retrieves relevant information from a curated Spotify FAQ knowledge base and generates helpful responses. It also supports optional Spotify Web API integration to search for tracks in the Spotify catalog.

## Technologies Used

* Python
* Google Colab
* Sentence-Transformers (`all-MiniLM-L6-v2`)
* Hugging Face Transformers (`Qwen/Qwen2.5-1.5B-Instruct`)
* Requests
* Spotify Web API (Client Credentials flow)

## Features

* Spotify FAQ knowledge-base retrieval
* Semantic search using sentence embeddings
* AI-generated answers to user questions
* Interactive chatbot interface in the notebook
* Optional Spotify catalog track search
* Support for questions about Spotify features, playlists, Premium, and music discovery

## Project

Developed as a learning project to explore Retrieval-Augmented Generation (RAG), NLP embeddings, AI chatbot development, and API integration.

## How to Run

1. Open the notebook in Google Colab.
2. Run the installation and setup cells.
3. Run the knowledge-base and model initialization cells.
4. Start the chatbot and enter questions when prompted.
5. To enable live Spotify track search, provide Spotify Web API Client ID and Client Secret credentials when requested.

## Note

A GPU runtime is recommended for faster model inference. Spotify API credentials are only required for the optional live track-search feature.
