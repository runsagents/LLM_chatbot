# PDF question answering with GPT-4

[August 2023 source](https://github.com/runsagents/LLM_chatbot/tree/35b8f4e7d0a7dd6eb114379fa09fa786fe508deb) · [Setup notes](https://github.com/runsagents/LLM_chatbot/blob/fb62d749dc928b211d2edfb8ece6b1e6ff343d23/README.md)

I wanted to ask one question across several PDFs and check the answer without searching each file by hand. I [changed the prompt](https://github.com/runsagents/LLM_chatbot/blob/35b8f4e7d0a7dd6eb114379fa09fa786fe508deb/utils/makechain.ts#L12-L28) so GPT-4 would suggest three follow-up questions based on the passages the app found.

## From a question to its sources

The app uses retrieval-augmented generation (RAG). It searches the documents first, then includes the passages it finds in the model’s prompt.

1. [Index the PDFs](https://github.com/runsagents/LLM_chatbot/blob/35b8f4e7d0a7dd6eb114379fa09fa786fe508deb/scripts/ingest-data.ts#L13-L41). The script splits the text into chunks of up to 1,000 characters with up to 200 characters of overlap. It uses OpenAI embeddings to index those chunks in Pinecone.
2. [Resolve a follow-up](https://github.com/runsagents/LLM_chatbot/blob/35b8f4e7d0a7dd6eb114379fa09fa786fe508deb/utils/makechain.ts#L5-L38). LangChain uses the conversation history to turn the follow-up into a standalone question, retrieves relevant passages and sends them to GPT-4.
3. [Inspect the evidence](https://github.com/runsagents/LLM_chatbot/blob/35b8f4e7d0a7dd6eb114379fa09fa786fe508deb/pages/index.tsx#L177-L204). Each source expands to show the passage and the file it came from.

## What I could verify

I used the [bundled PDF loader](https://github.com/runsagents/LLM_chatbot/blob/35b8f4e7d0a7dd6eb114379fa09fa786fe508deb/utils/customPDFLoader.ts#L30-L47). It reads each PDF as a single document, so the app can show the passage and file name but can’t identify the page.

The [prompt](https://github.com/runsagents/LLM_chatbot/blob/35b8f4e7d0a7dd6eb114379fa09fa786fe508deb/utils/makechain.ts#L12-L20) lets GPT-4 give its own answer when the PDFs lack evidence. I still have to check whether the listed passages support the answer.

This archive preserves the 2023 implementation and dependencies. The original documents and Pinecone index are outside the repository.

Adapted from [Mayo Oshin’s PDF chatbot](https://github.com/mayooear/ai-pdf-chatbot-langchain/tree/66d183f6b207fa1d92153a430c620c58b01e9b1c).
