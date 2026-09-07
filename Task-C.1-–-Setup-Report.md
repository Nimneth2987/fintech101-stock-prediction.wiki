COS30018 – Intelligent Systems
Option C – Task C.1 Report
Student: Nimneth  
Project: FinTech101 – Stock Price Prediction System  

# 1. Introduction
This report documents the completion of Task C.1 for the FinTech101 stock‑prediction project. The task required setting up the development environment, running the initial code base (v0.1), testing the reference project (P1), creating a GitHub repository, and preparing documentation. This report includes environment setup details, testing results with screenshots, and an initial comparison between v0.1 and P1.

# 2. Environment Setup
I created a Python virtual environment using venv and installed all required libraries, including NumPy, Pandas, Matplotlib, Scikit‑Learn, TensorFlow, Pandas‑DataReader, and yfinance. A requirements.txt file was generated using pip freeze to ensure reproducibility.

<img width="1917" height="1010" alt="image" src="https://github.com/user-attachments/assets/1f772848-a4a3-4415-92b9-18eb75904a9a" />
(Screenshot 1: Virtual environment activated + requirements.txt visible in VS Code.)

# 3. Testing v0.1 (Canvas Code)
The v0.1 codebase (stock-prediction.py) is a minimal LSTM model based on a YouTube tutorial. The script executed successfully, trained the model, and produced a plot showing actual vs predicted stock prices.

<img width="975" height="336" alt="image" src="https://github.com/user-attachments/assets/8e5c05c0-2532-49d5-904e-8316e9783943" />
(Screenshot 2:Terminal showing v0.1 running.)

<img width="975" height="518" alt="image" src="https://github.com/user-attachments/assets/e2707302-dda0-42b2-a211-18e5b650ec24" />
(Screenshot 3:v0.1 prediction plot (Actual vs Predicted)

# 4. Testing P1 (Reference Project)
The P1 project provides a more advanced and modular stock‑prediction system. It includes separate training and testing scripts, TensorBoard logging, and model checkpoint saving. Training and testing were executed successfully.

<img width="975" height="518" alt="image" src="https://github.com/user-attachments/assets/313a8dcc-27e4-46fb-8892-e084f9acaa06" />
(Screenshot 4: P1 training logs)

<img width="960" height="1223" alt="image" src="https://github.com/user-attachments/assets/5a5b43d5-edc8-4bd4-987c-5018b7fe4aff" />
(Screenshot 5: P1 folder structure.)

<img width="975" height="528" alt="image" src="https://github.com/user-attachments/assets/cdc92cdd-b1ff-4e9e-8474-a1afdc29e45a" />
(Screenshot 6: P1 results folder with .weights.h5.)

# # 5. GitHub Repository Setup
A public GitHub repository named fintech101-stock-prediction was created.
I committed v0.1, P1, and the requirements file, then pushed everything to the main branch.
A README.md file was added to document the project.

<img width="1917" height="867" alt="Screenshot 2026-09-07 003944" src="https://github.com/user-attachments/assets/16da01c1-d25d-4f8c-bc3a-f3344a4c89b4" />
(Screenshot 6: GitHub repository showing v0.1 committed on main branch.)

# # 6. Understanding of v0.1
The v0.1 codebase is functional but limited. It uses only the closing price, lacks feature scaling, has no modular data‑processing pipeline, and uses a basic LSTM architecture. These limitations will be addressed in Task C.2 and later tasks.

# # 7. Comparison Between v0.1 and P1
P1 provides better prediction quality due to:

* Multi‑feature input

* Proper data scaling

* Checkpoint saving

* TensorBoard logging

* More flexible architecture

A “better” prediction is defined as one that more closely follows actual stock trends and shows lower error metrics. Based on this, P1 clearly outperforms v0.1.

# 8. Conclusion
All Task C.1 requirements have been completed:

* Environment setup

* Requirements file

* v0.1 tested

* P1 tested

* GitHub repository created

* README added

* Wiki documentation prepared

This establishes a solid foundation for Task C.2.









