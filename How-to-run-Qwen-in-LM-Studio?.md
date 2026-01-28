## Local AI: Running LLMs on Your Windows (Offline)
This guide covers building a local AI (Local AI) that uses only your computer's resources, without an external server. This guide covers how to run the latest model, Qwen, using LM Studio.

## 1. Why Local AI?
* Privacy: Your conversations are not sent to external servers, ensuring complete privacy.

* No Internet: You can use AI anytime, anywhere, even without an internet connection.

* Customization: You can choose from a variety of open-source models to suit your hardware performance.

## 2. Installing LM Studio
* Visit the official LM Studio website.

* Click the Download LM Studio for Windows button to download and run the installation file.

* Once the installation is complete, launch the program.

## 3. Search and Download the Qwen Model
Click the **magnifying glass icon (Search)** in the left sidebar.

* Enter **"Qwen"** in the search field. (This is a high-performance open-source model created by Alibaba.)

* Select the desired version (e.g., Qwen2.5-7B-Instruct) from the search results.

* Select the Quantization version that matches your computer specifications in the right panel and click Download.

* Tip: If your graphics card memory (VRAM) is insufficient, we recommend the 'Q4_K_M' version.

## 4. Start a Chat with AI
Click the **speech bubble icon (AI Chat)** on the left sidebar.

* Click **"Select a model to load"** at the top and select the Qwen model you just downloaded.

* Once the model loads, ask your question in the input field below!

## Installation Errors and Exceptions (Troubleshooting)
## 1. When an "Out of Memory (VRAM)" error occurs while loading a model
Cause: The model size is larger than the graphics card memory (VRAM).

Solution: * Select a model with smaller parameters (e.g., 1.5B or 3B instead of 7B).

Download a version with a higher quantization level (e.g., Q2_K or Q3_K).

Adjust the "GPU Offload" setting to utilize system memory (RAM).

## 2. When the AI's response speed is too slow
Cause: The calculation may be performed solely on the CPU or hardware acceleration may not be enabled.

Solution: * Check that "GPU Offload" is enabled in the right-hand settings panel and increase the slider all the way up.

If you're using an NVIDIA graphics card, update to the latest driver.

## 3. When a "Model Architecture Not Supported" message appears
Cause: The LM Studio version you're using is too old to recognize the architecture of the latest Qwen model.

Solution: * Update LM Studio to the latest version.

Check that the GGUF format is the latest version and download it again.

## 4. When blocked by a security program (antivirus)
Symptom: The program fails to run or model downloads are interrupted.

Solution: * Add the LM Studio executable to your antivirus exceptions list or temporarily disable real-time monitoring before proceeding with the installation.