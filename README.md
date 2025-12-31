# LLaMA2-Edge-Compression

LLaMA-2-7B Compression Pipeline for Edge Deployment
This project demonstrates a 4-stage compression pipeline to deploy a LLaMA-2-7B model on a Raspberry Pi 4 (4GB RAM), reducing the model size from 13.5 GB to 3.29 GB.

🛠 Compression Techniques Used
Structured Pruning: Removed 20% of FFN neurons based on activation sensitivity.

SmoothQuant: Suppressed outliers to enable aggressive 8-bit/4-bit quantization.

Mixed-Precision Quantization: Optimized bit-width allocation via sensitivity analysis.

GGUF Conversion: Formatted for efficient CPU inference using llama.cpp.

📊 Key Results
Compression Ratio: 75.6% reduction in size.

Performance: Successful inference on Raspberry Pi 4 without specialized accelerators.

Accuracy: Maintained coherent text generation (Perplexity change: 8.47 -> 11.40).

📂 Repository Content
notebooks/: Contains the full Python pipeline for pruning and quantization.

docs/: Includes the full technical report, presentation source, and visual deployment guide.

deployment/: Links to the live Gradio demo for model interaction.