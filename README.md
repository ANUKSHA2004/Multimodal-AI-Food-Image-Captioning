# 🍽️ Multimodal AI – Food Image Captioning and Data Enrichment

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![IBM](https://img.shields.io/badge/IBM-watsonx.ai-052FAD?style=for-the-badge)
![LLaMA](https://img.shields.io/badge/Meta-LLaMA_4-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![GenAI](https://img.shields.io/badge/Generative_AI-8A2BE2?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![JSON](https://img.shields.io/badge/JSON-000000?style=for-the-badge&logo=json&logoColor=white)

## 📌 Overview

This project demonstrates how Multimodal Large Language Models (MLLMs)
can combine visual and textual information to enrich structured datasets.

The application uses Meta LLaMA 4 Maverick through IBM watsonx.ai to
generate descriptive captions for food images and restaurant visit
photographs.

Generated captions are integrated into existing JSON records to create
a richer knowledge base for recommendation systems, semantic search,
and Generative AI applications.

## 🎯 Problem Statement

Traditional restaurant datasets primarily contain textual information
such as food names, ingredients, customer reviews, and restaurant details.

Images provide additional information about food presentation,
visible ingredients, texture, portion size, and restaurant ambience.

This project extracts visual information through multimodal inference
and integrates it with existing textual records.

## 🚀 Objectives

- Process multimodal datasets containing text and images.
- Generate descriptive food image captions.
- Implement context-aware restaurant image captioning.
- Integrate customer reviews with visual information.
- Automate image processing and dataset augmentation.
- Preserve existing JSON records during enrichment.
- Prepare datasets for downstream AI applications.

## 🏗️ System Architecture

![System Architecture](assets/multimodal_architecture.png)

### Architecture Components

| Component | Responsibility |
|-----------|----------------|
| Recipe Dataset | Provides food names and recipe metadata |
| User Review Dataset | Provides customer reviews and image URLs |
| Image Preprocessing | Loads and prepares images |
| Base64 Encoding | Converts images into encoded representations |
| Prompt Engineering | Provides task-specific instructions |
| LLaMA 4 Maverick | Performs multimodal inference |
| IBM watsonx.ai | Provides model inference infrastructure |
| Retry Mechanism | Handles temporary image download failures |
| JSON Augmentation | Integrates captions into existing records |
| Output Storage | Saves enriched datasets |

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| LLaMA 4 Maverick | Vision-language inference |
| IBM watsonx.ai | Foundation model access |
| Pillow | Image processing |
| Matplotlib | Image visualization |
| Requests | Image retrieval from URLs |
| Tenacity | Retry and exponential backoff |
| Base64 | Image encoding |
| JSON | Structured data storage |
| Jupyter Notebook | Interactive development |

## 🧠 Model Configuration

| Parameter | Configuration |
|-----------|---------------|
| Model | Meta LLaMA 4 Maverick |
| Platform | IBM watsonx.ai |
| Input | Image and text |
| Output | Natural language caption |
| Maximum Tokens | 300 |
| Image Encoding | Base64 |
| Inference Method | Chat API |

### Model ID

```python
meta-llama/llama-4-maverick-17b-128e-instruct-fp8
```

## 📂 Project Structure

```text
Multimodal-AI-Food-Image-Captioning/
│
├── assets/
│   ├── multimodal_architecture.png
│   ├── recipe_data.png
│   ├── food_image.png
│   ├── generated_caption.png
│   ├── batch_processing.png
│   ├── user_review.png
│   ├── review_image.png
│   ├── contextual_caption.png
│   └── final_output.png
│
├── data/
│   ├── Recipes.json
│   ├── Synthetic-User-Reviews.json
│   └── synthetic-recipe-images.zip
│
├── output/
│   ├── augmented_recipe_data.json
│   └── augmented_user_review_data.json
│
├── M1L2_Process_Multimodal_Data_with_LLMs.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## 🔬 Project Implementation

### Module 1 – Food Recipe Image Captioning

The first module processes food recipe images and generates
descriptions using recipe names as contextual information.

#### Step 1 – Data Exploration

- Load the recipe JSON dataset.
- Inspect metadata and data types.
- Identify corresponding food images.
- Visualize sample images.

![Recipe Data](assets/recipe_data.png)

![Food Image](assets/food_image.png)

#### Step 2 – Vision Model Configuration

- Initialize IBM watsonx.ai credentials.
- Configure LLaMA 4 Maverick.
- Encode images using Base64.
- Construct multimodal messages.
- Generate natural language responses.

#### Step 3 – Prompt Engineering

The food captioning prompt focuses on:

- Visible ingredients
- Food appearance
- Cooking style when identifiable
- Texture and color
- Presentation
- Garnishing
- Portion size

![Generated Caption](assets/generated_caption.png)

#### Step 4 – Batch Image Captioning

The application iterates through recipe records, generates
captions, and stores the results in an additional field named
`image_description`.

![Batch Processing](assets/batch_processing.png)

---

### Module 2 – Context-Aware User Review Analysis

The second module combines restaurant photographs with written
customer reviews to generate contextual image descriptions.

#### Step 1 – User Review Data Exploration

- Load synthetic customer reviews.
- Extract review metadata.
- Convert string representations of image URLs into Python lists.
- Retrieve images using HTTP requests.

![User Review](assets/user_review.png)

![Review Image](assets/review_image.png)

#### Step 2 – Context-Aware Prompt Engineering

The model receives both the restaurant image and the associated
customer review.

The prompt focuses on visible restaurant features while
distinguishing customer opinions from visual observations.

![Contextual Caption](assets/contextual_caption.png)

#### Step 3 – Automated Data Augmentation

- Retrieve review images.
- Retry unsuccessful image downloads.
- Generate context-aware captions.
- Associate captions with corresponding review records.
- Export the enriched JSON dataset.

![Final Output](assets/final_output.png)

## 💡 Key Features

### Multimodal Understanding

Processes text and images together using a vision-language model.

### Context-Aware Image Captioning

Uses recipe names and customer reviews to guide caption generation.

### Automated Data Enrichment

Adds generated image descriptions to existing JSON records.

### Intelligent Prompt Design

Uses separate prompt templates for food images and restaurant
review images.

### Error Handling

Implements retry mechanisms and exception handling for image
retrieval and processing failures.

### Exponential Backoff

Uses the Tenacity library to retry unsuccessful image downloads
with progressively increasing waiting intervals.

## 📝 Example Output

The following examples illustrate the intended output structure.

### Food Recipe Data

```json
{
    "name": "Margherita Pizza",
    "image_description": "A round pizza topped with melted mozzarella, red tomato sauce and fresh basil leaves. The crust appears golden brown with lightly charred edges."
}
```

### User Review Data

```json
{
    "review": "The food presentation was excellent.",
    "image_description": [
        "The photograph shows a carefully arranged dish with colorful vegetables and fresh garnishing. The presentation supports the reviewer's positive comments."
    ]
}
```

## ⚙️ Installation and Setup

### Step 1 – Clone the Repository

```bash
git clone https://github.com/ANUKSHA2004/Multimodal-AI-Food-Image-Captioning.git

cd Multimodal-AI-Food-Image-Captioning
```

### Step 2 – Create a Virtual Environment

```bash
python -m venv venv
```

### Step 3 – Activate the Environment

Windows

```bash
venv\Scripts\activate
```

macOS and Linux

```bash
source venv/bin/activate
```

### Step 4 – Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 5 – Configure IBM watsonx.ai

Configure the appropriate IBM Cloud credentials, project ID,
service endpoint, and model access.

The original implementation uses the IBM Skills Network environment.
Local execution requires separate authentication configuration.

### Step 6 – Launch Jupyter Notebook

```bash
jupyter lab
```

Open the project notebook and execute the cells sequentially.

Update the input and output paths to match the repository structure.

## 📊 Generated Datasets

| Output File | Description |
|-------------|-------------|
| augmented_recipe_data.json | Recipe records enriched with food image captions |
| augmented_user_review_data.json | Customer reviews enriched with contextual image captions |

## 🔍 Challenges and Solutions

| Challenge | Solution |
|-----------|----------|
| Unstructured visual information | Vision-language model inference |
| Missing textual context | Context-aware prompt engineering |
| Image transmission | Base64 encoding |
| Temporary network failures | Exponential backoff |
| Multiple review images | List-based caption storage |
| Dataset consistency | JSON record augmentation |
| Speculative descriptions | Prompts emphasizing visible evidence |

## 🌐 Real-World Applications

- AI-powered food recommendation systems
- Intelligent restaurant discovery platforms
- Multimodal Retrieval-Augmented Generation
- Food image search engines
- Customer experience analytics
- Automated menu description generation
- Digital food catalog management
- Personalized dining recommendations
- Multimodal knowledge bases

## 🔮 Future Enhancements

- Integration with vector databases
- Multimodal semantic search
- CLIP-based image embeddings
- Personalized restaurant recommendations
- RAG-based food assistant
- Streamlit interactive dashboard
- FastAPI deployment
- Automated caption quality evaluation
- Parallel image processing
- Model inference cost monitoring

## 📚 Learning Outcomes

- Working with multimodal foundation models.
- Integrating IBM watsonx.ai with Python.
- Implementing vision-language inference.
- Designing context-aware prompts.
- Processing images using Base64 encoding.
- Implementing retry mechanisms.
- Building enriched JSON datasets.
- Preparing multimodal knowledge for AI applications.

## 🙏 Acknowledgements

Developed as part of the Process Multimodal Data with LLMs
hands-on lab through IBM Skills Network Labs and Coursera.

## 👩‍💻 Author

**Anuksha K**

M.Tech — Data Science

Areas of Interest: Artificial Intelligence, Generative AI,
Multimodal Learning, Computer Vision and Data Science.
