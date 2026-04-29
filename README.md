# FetalAI: Fetal Health Prediction System

## Project Description

"FetalAI" employs machine learning to predict and monitor fetal health during pregnancy. By analyzing various parameters from medical records and real-time monitoring devices, the system predicts potential complications and monitors fetal well-being. This proactive approach aids healthcare providers in early intervention and personalized care, improving pregnancy outcomes.

### Scenarios
1. **Early Intervention:** Healthcare providers use FetalAI to detect early signs of fetal distress, enabling timely interventions and reducing the risk of complications during pregnancy and childbirth.
2. **Remote Monitoring:** Pregnant individuals utilize FetalAI for remote fetal health monitoring, allowing them to track their baby's well-being from the comfort of their homes, reducing the need for frequent clinic visits and enhancing convenience.
3. **Risk Prediction:** FetalAI predicts the risk of preterm birth or other pregnancy complications based on individual health data, enabling healthcare providers to implement preventive measures and tailor care plans for high-risk pregnancies, ultimately improving maternal and fetal outcomes.

## Technical Architecture

- **Data Source:** Fetal health dataset with 21 features including baseline value, accelerations, decelerations, uterine contractions, and histogram data.
- **Model:** Machine learning classification model (Random Forest) trained to predict fetal health status: Normal (1.0), Suspect (2.0), Pathological (3.0).
- **Web Framework:** Flask application with HTML/CSS frontend for user interaction.

## Project Flow

1. User interacts with the UI to enter fetal health parameters.
2. Entered input is analyzed by the trained model.
3. Prediction is showcased on the UI.

## Installation and Setup

1. Ensure Python 3.7+ is installed.
2. Install required packages:
   ```
   pip install pandas numpy scikit-learn matplotlib seaborn flask joblib
   ```
3. Run the training notebook `Training/fetal_health_training.ipynb` to generate the model.
4. Run the Flask app:
   ```
   python app.py
   ```
5. Open browser at `http://127.0.0.1:5000`

## Model Performance

- **Accuracy:** 92.72%
- **Precision:** 92.46%
- **Recall:** 92.72%
- **F1-Score:** 92.43%

## Features

The model uses 21 input features:
- Baseline value
- Accelerations
- Fetal movement
- Uterine contractions
- Light decelerations
- Severe decelerations
- Prolongued decelerations
- Abnormal short term variability
- Mean value of short term variability
- Percentage of time with abnormal long term variability
- Mean value of long term variability
- Histogram width, min, max, number of peaks, zeroes, mode, mean, median, variance, tendency

## File Structure

```
FetalAI/
├── app.py                 # Flask application
├── model.pkl             # Trained model
├── scaler.pkl            # Feature scaler
├── templates/
│   └── index.html        # Main web page
├── static/
│   └── style.css         # CSS styling
└── Training/
    └── fetal_health_training.ipynb  # Model training notebook
```

## Business Requirements

- Accurate prediction of fetal health status
- User-friendly web interface
- Real-time prediction capability
- Scalable for medical use

## Social/Business Impact

- Improves maternal and fetal health outcomes
- Reduces healthcare costs through early intervention
- Enables remote monitoring for better accessibility
- Supports evidence-based medical decision making

## Future Enhancements

- Integration with real medical devices
- Mobile app development
- Additional ML models for comparison
- Real-time data streaming
- User authentication and data privacy