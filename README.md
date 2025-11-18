# OrgaRec: Organic vs Recyclable Waste Classification

A waste classification system that uses deep learning to automatically classify waste images into **Organic** or **Recyclable** categories. Built with TensorFlow/Keras and Streamlit.

## Features

- **Image Classification**: Upload waste images and get instant predictions
- **Deep Learning Model**: Trained Keras model with high accuracy
- **User-Friendly Interface**: Web-based Streamlit app
- **Real-Time Predictions**: Fast inference on CPU or GPU

## Project Structure

```
├── app.py                              # Streamlit application
├── wasteclassification_model.keras     # Pre-trained Keras model
├── requirements.txt                    # Python dependencies
├── README.md                          # This file
└── TRAIN_wasteclassification/         # Training dataset (images)
    ├── O/                             # Organic waste images
    └── R/                             # Recyclable waste images
```

## Requirements

- Python 3.10+
- TensorFlow 2.20.0
- Streamlit 1.50.0
- Pillow, NumPy

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/NPratik404/OrgaRec-Snap.-Sort.-Sustain.git
   cd OrgaRec-Snap.-Sort.-Sustain
   ```

2. **Create a virtual environment** (optional but recommended):
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## Usage

Run the Streamlit app:

```bash
streamlit run app.py
```

The app will open in your browser (typically http://localhost:8501). Upload an image of waste, and the model will classify it as **Organic** or **Recyclable** with a confidence score.

## Model Details

- **Input Size**: 244×244 RGB images
- **Output**: Binary classification (Organic / Recyclable)
- **Architecture**: CNN with Conv2D, MaxPooling, Flatten, Dense layers
- **Final Activation**: Sigmoid

## Preprocessing

Images are automatically:
- Resized to 244×244 pixels
- Normalized to [0, 1] range
- Converted to RGB format if needed

## Results

The model outputs probability scores for each class and selects the class with the highest confidence.

## Contributing

Feel free to fork, improve, and submit pull requests!

## License

This project is open source and available under the MIT License.

## Author

**Pratik Nagare**  
GitHub: [@NPratik404](https://github.com/NPratik404)

---

**Note**: The training and test image datasets are excluded from the repository due to size. You can add your own datasets in the `TRAIN_wasteclassification/` and `TEST_wasteclassification/` directories if needed.
