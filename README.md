# AI Organizational Assistant Chatbot

## Aim
To develop an AI-powered chatbot using Natural Language Processing and Deep Learning techniques that can assist employees in a public sector organization by answering queries related to HR policies, IT support, and organizational documents.

## Objective
The objective of this project is to design a secure and intelligent chatbot system that helps employees quickly obtain information about organizational policies and support services. The system should also process uploaded documents and provide useful insights such as summaries and extracted information.

## Features
• Employee chatbot for HR and IT related questions  
• Document upload and processing (PDF)  
• Retrieval Augmented Generation (RAG) based question answering  
• Document summarization  
• Email-based Two Factor Authentication (2FA)  
• Profanity / bad language filtering  
• Chat history interface  
• Response generation using AI models  
• Multi-user capable architecture  

## Algorithm

Step 1: User Authentication  
1. User enters organization email address.  
2. System generates a 6-digit OTP.  
3. User enters the OTP for verification.  
4. If OTP is correct, access to the chatbot is granted.

Step 2: Document Upload  
1. User uploads HR or IT policy document in PDF format.  
2. The system loads the document for processing.

Step 3: Document Processing  
1. The document is split into smaller text chunks.  
2. Each chunk is converted into embeddings.

Step 4: Vector Database Creation  
1. Generated embeddings are stored in a FAISS vector database.  
2. This enables fast similarity search for queries.

Step 5: User Query Input  
1. User enters a question in the chat interface.  
2. The system checks the input for inappropriate language using a profanity filter.

Step 6: Retrieval Augmented Generation (RAG)  
1. The system retrieves relevant document chunks from the vector database.  
2. These chunks are used as context for the language model.

Step 7: Response Generation  
1. The Gemini AI model processes the question and retrieved context.  
2. The chatbot generates a professional and concise response.

Step 8: Display Response  
1. The response is displayed in the chat interface.  
2. The conversation is stored in the session history.

## System Architecture

User  
↓  
Streamlit Interface  
↓  
OTP Authentication  
↓  
Document Processing  
↓  
Vector Database (FAISS)  
↓  
Retrieval Augmented Generation  
↓  
Gemini AI Model  
↓  
Chatbot Response

## Technologies Used

Python  
Streamlit  
LangChain  
Google Gemini API  
FAISS Vector Database  
PyPDFLoader  
Recursive Character Text Splitter  
Better Profanity Filter  

## Required Libraries

streamlit  
langchain  
langchain-community  
langchain-google-genai  
faiss-cpu  
better-profanity  
pypdf  

## Installation

1. Clone the repository

2. Navigate to the project folder

cd ai-organizational-chatbot

3. Install required packages

pip install -r requirements.txt

4. Add your Gemini API key inside the Python file.

5. Run the application

streamlit run main.py

## Expected Output

• Secure OTP based login  
• Upload HR or IT policy documents  
• Ask questions related to policies  
• AI generates accurate responses  
• Summarized document information  
• Filtered professional conversation  

## Conclusion

This project demonstrates how Artificial Intelligence, Natural Language Processing, and Retrieval Augmented Generation can be used to build an intelligent assistant for organizations. The chatbot improves efficiency by helping employees quickly access information from organizational documents while maintaining security and professionalism.
