# AI-Multi-Source-Research-and-Text-Generation-Tool
Retrieval-augmented chatbot using a 4-bit Qwen2.5-3B-Instruct model, Wikipedia and web search context, and a Gradio interface.
A local-LLM web app with two modes. Generative mode writes freely. Query mode retrieves context from Wikipedia and DuckDuckGo (with a Reddit/X search fallback) and instructs the model to answer only from that context, or say it doesn't have enough information. It runs on a quantized model with Unsloth in Google Colab and is served through Gradio.
