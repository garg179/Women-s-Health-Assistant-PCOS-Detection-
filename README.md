# Women's Health Assistant

## Project Description

Women's Health Assistant is a comprehensive web application designed to support women's health by providing tools for Polycystic Ovary Syndrome (PCOS) detection, period tracking, personalized diet planning, and image-based PCOS detection using ultrasound images. This application leverages machine learning models to offer accurate predictions and recommendations, making it a one-stop solution for women's health management.

This project was developed as a minor project during B.Tech studies, focusing on integrating data science, machine learning, and web development to address real-world health challenges.

## Features

- **PCOS Detection**: Predicts the likelihood of PCOS based on user-inputted medical parameters such as age, weight, BMI, blood group, pulse rate, and various symptoms like hair growth, skin darkening, and weight gain.
- **Period Tracker**: Allows users to input their last period date and average cycle length to track menstrual cycles and predict the next period date.
- **Diet Plan Generator**: Generates personalized PCOS-friendly diet plans based on user weight, activity level, and dietary preferences (regular, vegetarian, vegan). Includes macronutrient breakdown and meal suggestions.
- **Image-based PCOS Detection**: Enables users to upload ultrasound images for automated PCOS detection using a trained TensorFlow model.

## Tech Stack

- **Programming Language**: Python
- **Web Framework**: Streamlit
- **Machine Learning Libraries**:
  - TensorFlow/Keras (for image processing and deep learning models)
  - scikit-learn (for traditional ML models)
  - joblib (for model serialization)
- **Data Processing**: NumPy, Pandas
- **Visualization**: Matplotlib
- **Other Dependencies**: As listed in `requirements.txt`

## Installation and Setup

### Prerequisites
- Python 3.8 or higher
- pip (Python package installer)

### Steps
1. **Clone the Repository**:
   ```
   git clone <repository-url>
   cd Last_yr_btech_proj/Minor_project/PCOS_Detection
   ```

2. **Install Dependencies**:
   ```
   pip install -r requirements.txt
   ```

3. **Ensure Model Files**:
   - The pre-trained models are located in the `model/exported_model/` directory.
   - `data_model.pkl`: Machine learning model for PCOS prediction based on parameters.
   - `image_model.keras`: TensorFlow model for image-based PCOS detection.
   - Ensure these files are present before running the application.

4. **Run the Application**:
   ```
   streamlit run app.py
   ```

5. **Access the App**:
   - Open your web browser and navigate to the URL provided by Streamlit (usually `http://localhost:8501`).

### Notes
- The application uses pre-trained models, so no additional training is required.
- For image-based detection, ensure uploaded images are in JPG, JPEG, or PNG format and are clear ultrasound scans.

## Usage

1. **Home**: Overview of the application and navigation options.
2. **PCOS Detection**: Fill in the required medical parameters and click "Predict" to get results.
3. **Period Tracker**: Enter your last period date and average cycle length, then click "Track" to see the predicted next period date.
4. **Diet Plan**: Input your weight, activity level, and preferences, then click "Generate Diet Plan" for personalized recommendations.
5. **Image-based PCOS Detection**: Upload an ultrasound image and view the detection result.

## Contributing

Contributions are welcome! If you'd like to improve the application, add features, or fix bugs:
1. Fork the repository.
2. Create a new branch for your changes.
3. Make your modifications.
4. Submit a pull request with a clear description of your changes.

## License

This project is licensed under the MIT License. See the LICENSE file for more details.

## Contact

For questions or feedback, please reach out to the project maintainer.
