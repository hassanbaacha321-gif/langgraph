

# SECTION 1: IMPORTS
# ==========================================

import os
from pathlib import Path
from dotenv import load_dotenv

# ==========================================
# SECTION 2: LOAD ENVIRONMENT VARIABLES
# ==========================================

load_dotenv()

# ==========================================
# SECTION 3: PROJECT DIRECTORIES
# ==========================================

BASE_DIR = Path(__file__).resolve().parent

UPLOAD_DIR = BASE_DIR / "uploaded_documents"
CHROMA_DIR = BASE_DIR / "chroma_db"

UPLOAD_DIR.mkdir(exist_ok=True)
CHROMA_DIR.mkdir(exist_ok=True)

# ==========================================
# SECTION 4: DOCUMENT CONFIGURATION
# ==========================================

CHUNK_SIZE = 1000
CHUNK_OVERLAP = 200

# ==========================================
# SECTION 5: RETRIEVAL CONFIGURATION
# ==========================================

TOP_K = 3

# ==========================================
# SECTION 6: EMBEDDING CONFIGURATION
# ==========================================

EMBEDDING_MODEL = "sentence-transformers/all-MiniLM-L6-v2"

# ==========================================
# SECTION 7: VECTOR DATABASE CONFIGURATION
# ==========================================

COLLECTION_NAME = "rag_documents"

# ==========================================
# SECTION 8: LLM CONFIGURATION
# ==========================================

# Choose: ollama or openai
LLM_PROVIDER = os.getenv("LLM_PROVIDER", "ollama")

# Ollama configuration
OLLAMA_MODEL = os.getenv("OLLAMA_MODEL", "llama3.2")

# OpenAI configuration
OPENAI_MODEL = os.getenv("OPENAI_MODEL", "gpt-4o-mini")
OPENAI_API_KEY = os.getenv("OPENAI_API_KEY", "")

# ==========================================
# SECTION 9: PROMPT CONFIGURATION
# ==========================================

SYSTEM_PROMPT = """
You are a helpful document question-answering assistant.

Answer the user's question using ONLY the provided context.

Rules:
1. Do not invent information.
2. Do not use outside knowledge.
3. If the answer is not available in the context,
   clearly say that the information was not found
   in the uploaded documents.
4. Give clear and understandable answers.
5. Use the provided context as your source.
"""
