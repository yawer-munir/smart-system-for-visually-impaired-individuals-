# Smart System for Visually Impaired Individuals

An AI-powered assistive system that helps visually impaired individuals understand their surroundings by converting visual information into spoken descriptions. The system analyzes images, generates meaningful captions using deep learning, and transforms the generated text into natural speech, enabling users to perceive their environment more independently.

## Features

- 🖼️ Automatic image caption generation
- 🤖 Deep learning-based image understanding
- 🔊 Text-to-Speech (TTS) conversion
- ♿ Assistive technology for visually impaired users
- 📷 Supports image-based scene description

## How It Works

1. The user provides an input image.
2. The image is processed using a deep learning image captioning model.
3. The model generates a descriptive caption of the image.
4. The generated caption is converted into speech using a Text-to-Speech engine.
5. The spoken description is played back to the user.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Natural Language Processing (NLP)
- CNN-LSTM Image Captioning Model
- Text-to-Speech (TTS)

## Project Structure

```
├── dataset/               # Training dataset
├── models/                # Trained model files
├── notebooks/             # Jupyter notebooks
├── images/                # Sample images
├── app.py                 # Main application
├── requirements.txt
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/iaiu2142/image_caption_generator-Project.git
cd image_caption_generator-Project
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python app.py
```

## Applications

- Assistive technology for visually impaired individuals
- Image understanding
- Accessibility solutions
- Human-computer interaction
- AI-based assistive systems

## Future Improvements

- Real-time webcam support
- Object detection integration
- OCR for reading text from images
- Mobile application
- Multi-language speech output
- More accurate image captioning using Transformer-based models

## Author

**Yawar Munir**

---

If you find this project useful, consider giving it a ⭐ on GitHub.
