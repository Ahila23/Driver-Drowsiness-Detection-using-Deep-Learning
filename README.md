# Driver-Drowsiness-Detection-using-Deep-Learning
Deep Learning project for Driver Drowsiness Detection using CNN and MobileNetV2. The system detects driver fatigue through eye closure and yawning analysis using computer vision techniques. Includes image preprocessing, transfer learning, fatigue classification, and real-time driver alertness monitoring.

Project Overview
This project focuses on detecting driver drowsiness using Computer Vision and Deep Learning techniques. The system analyzes facial indicators such as eye closure and yawning behavior to identify driver fatigue levels and improve road safety.

The project uses:
Convolutional Neural Networks (CNN)
Transfer Learning with MobileNetV2
Image Processing
Real-time Fatigue Classification

The model classifies drivers into fatigue stages such as:
Alert
Mild Fatigue
Severe Fatigue

🎯 Problem Statement
Driver fatigue is one of the leading causes of road accidents worldwide. Traditional detection systems rely on vehicle behavior or wearable sensors, which are often intrusive and unreliable.

This project aims to develop a vision-based non-intrusive drowsiness detection system using facial image analysis.

The system detects:
Eye closure
Yawning behavior
Driver fatigue progression over time

🛠️ Technologies Used
Python
TensorFlow
Keras
OpenCV
NumPy
Matplotlib
Seaborn
CNN (Convolutional Neural Network)
MobileNetV2
Transfer Learning

📂 Project Workflow
1️⃣ Data Collection
Collected facial image datasets containing:
Eyes Open
Eyes Closed
Yawn
No Yawn

2️⃣ Data Preprocessing

Performed preprocessing techniques such as:

Image resizing (224×224)
Normalization
Data augmentation
Brightness adjustment
Horizontal flipping
Rotation and zoom
3️⃣ Model Development

Built two deep learning approaches:

✅ Custom CNN Model
Feature extraction using convolution layers
Classification of eye and mouth states
✅ Transfer Learning with MobileNetV2
Used pretrained ImageNet weights
Added custom classification layers
Improved accuracy and generalization

4️⃣ Model Training
Trained the model using:
Adam Optimizer
Binary/Categorical Crossentropy
Validation monitoring
Accuracy and loss tracking

5️⃣ Model Evaluation
Evaluated model performance using:
Accuracy Score
Confusion Matrix
Precision & Recall
Validation Loss
Prediction Visualization

🔍 Fatigue Classification Logic
The system converts predictions into fatigue levels:
Prediction	Fatigue Level
Open + No Yawn	Alert
Yawn	Mild Fatigue
Closed Eyes	Severe Fatigue

📈 Driver Fatigue Progression Analysis
The project simulates continuous driving sessions and tracks fatigue progression over time.

Features include:
Sequential prediction analysis
Fatigue stage tracking
Fatigue progression curve visualization
Transition detection between alert and drowsy states

📊 Results
✅ Successfully classified driver alertness using facial indicators.
✅ Achieved accurate eye state and yawning detection.
✅ Built an explainable fatigue detection system.
✅ Generated fatigue progression insights over time.
✅ Improved road safety monitoring using AI-based driver analysis.

💼 Real-World Business Use Cases
Driver Safety Monitoring
Accident Prevention Systems
Fleet Management Analytics
Smart Transportation Systems
ADAS (Advanced Driver Assistance Systems)
Autonomous Vehicle Safety

📊 Sample Outputs
Accuracy & Loss Curves
Confusion Matrix
Eye State Prediction
Yawn Detection
Fatigue Progression Curve

🔮 Future Improvements
Real-time webcam integration
Audio alert system
Mobile deployment
IoT-based smart vehicle integration
Real-time fatigue dashboard
