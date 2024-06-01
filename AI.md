# Network traffic classifier
#### Overview
The ML component of SNiFi involves developing and deploying machine learning models to classify network traffic in IoT environments as either **Attack** or **Benign** using the **CICIoT2023** dataset. Three machine learning models were trained on this dataset, and the model with the best performance was selected for deployment. This part of the project primarily relies on **Python** and the **scikit-learn** library.

#### Folder structure
```
├── ml
│   ├── config
│   │   ├── __init__.py
│   │   ├── config.yaml
│   ├── data
│   │   ├── preprocessed
│   │       ├── 0.001percent_original_labels.csv
│   │       ├── 0.005percent_2classes.csv
│   │       ├── 0.001percent_2classes.csv
│   ├── models
│   │   ├── RF_model_v1.1.0.pkl
│   │   ├── logistic_regression_model_v1.0.0.pkl
│   │   ├── scaler.pkl
│   │   ├── feature_columns.pkl
│   │   ├── random_forest_model-v1.0.0.pkl
│   │   ├── svm_bagging_model-v1.0.0.pkl
│   ├── notebooks
│   │   ├── SVM.ipynb
│   │   ├── data_analysis.ipynb
│   │   ├── logistic_regression.ipynb
│   │   ├── random_forest.ipynb
│   │   ├── random_forest_SMOTE.ipynb
│   ├── scripts
│   │   ├── data_handling.py
│   │   ├── train_smote.py
│   ├── utils
│   │   ├── connectivity_features.py
│   │   ├── feature_extraction.py
│   │   ├── supporting_functions.py
│   │   ├── communication_features.py
│   │   ├── dynamic_features.py
│   │   ├── layered_features.py
│   ├── tests
│   ├── Dockerfile
│   ├── auto_processor.py
│   ├── requirements.txt
│   ├── poetry.lock
│   ├── README.md
│   ├── app.py
│   ├── pyproject.toml
│   ├── start.sh
├── .gitignore
```

#### Dataset information
The CICIoT2023 dataset is used to develop the machine learning model for classifying network traffic. It includes various types of network traffic, categorized into **Attack** and **Benign** classes, providing a realistic representation of IoT network traffic and large-scale attacks.

#### CICIoT2023 dataset
**Source**: E. C. P. Neto, S. Dadkhah, R. Ferreira, A. Zohourian, R. Lu, A. A. Ghorbani. "[CICIoT2023: A real-time dataset and benchmark for large-scale attacks in IoT environment](https://www.mdpi.com/1424-8220/23/13/5941)," Sensor (2023). Detailed information about the dataset can be found on the [University of New Brunswick website](https://www.unb.ca/cic/datasets/iotdataset-2023.html). The dataset can be downloaded from [here](http://205.174.165.80/IOTDataset/CIC_IOT_Dataset2023/).

#### Glossary of features
1. **Flow_Duration**: Duration of the packet’s flow.
2. **Header_Length**: Header Length.
3. **Protocol_Type**: IP, UDP, TCP, IGMP, ICMP, Unknown (Integers).
4. **Duration**: Time-to-Live (ttl).
5. **Rate**: Rate of packet transmission in a flow.
6. **Srate**: Rate of outbound packets transmission in a flow.
7. **Drate**: Rate of inbound packets transmission in a flow.
8. **Fin_Flag_Number**: Fin flag value.
9. **Syn_Flag_Number**: Syn flag value.
10. **Rst_Flag_Number**: Rst flag value.
11. **Psh_Flag_Number**: Psh flag value.
12. **Ack_Flag_Number**: Ack flag value.
13. **Ece_Flag_Number**: Ece flag value.
14. **Cwr_Flag_Number**: Cwr flag value.
15. **Ack_Count**: Number of packets with ack flag set in the same flow.
16. **Syn_Count**: Number of packets with syn flag set in the same flow.
17. **Fin_Count**: Number of packets with fin flag set in the same flow.
18. **Urg_Count**: Number of packets with urg flag set in the same flow.
19. **Rst_Count**: Number of packets with rst flag set in the same flow.
20. **HTTP**: Indicates if the application layer protocol is HTTP.
21. **HTTPS**: Indicates if the application layer protocol is HTTPS.
22. **DNS**: Indicates if the application layer protocol is DNS.
23. **Telnet**: Indicates if the application layer protocol is Telnet.
24. **SMTP**: Indicates if the application layer protocol is SMTP.
25. **SSH**: Indicates if the application layer protocol is SSH.
26. **IRC**: Indicates if the application layer protocol is IRC.
27. **TCP**: Indicates if the transport layer protocol is TCP.
28. **UDP**: Indicates if the transport layer protocol is UDP.
29. **DHCP**: Indicates if the application layer protocol is DHCP.
30. **ARP**: Indicates if the link layer protocol is ARP.
31. **ICMP**: Indicates if the network layer protocol is ICMP.
32. **IPv**: Indicates if the network layer protocol is IP.
33. **LLC**: Indicates if the link layer protocol is LLC.
34. **Tot_Sum**: Summation of packets lengths in flow.
35. **Min**: Minimum packet length in the flow.
36. **Max**: Maximum packet length in the flow.
37. **Avg**: Average packet length in the flow.
38. **Std**: Standard deviation of packet length in the flow.
39. **Tot_Size**: Packet’s length.
40. **IAT**: The time difference with the previous packet.
41. **Number**: The number of packets in the flow.
42. **Magnitude**: (Average of the lengths of incoming packets in the flow + average of the lengths of outgoing packets in the flow)^0.5.
43. **Radius**: (Variance of the lengths of incoming packets in the flow + variance of the lengths of outgoing packets in the flow)^0.5.
44. **Covariance**: Covariance of the lengths of incoming and outgoing packets.
45. **Variance**: Variance of the lengths of incoming packets in the flow / variance of the lengths of outgoing packets in the flow.
46. **Weight**: Number of incoming packets × Number of outgoing packets.

#### Data reduction strategy
Given the hardware limitations and the large complexity of the dataset — nearly 13GB across 169 .csv files — a decision was made to develop an additional script. This script efficiently downsamples the dataset to create a smaller, more manageable subset for analysis, while preserving the variability and integrity of the data across all classes. The script strategically samples **0.001%** of the rows from each .csv file, ensuring a balanced representation from each label and utilizes a mapping function to convert protocol numbers to readable names, significantly enhancing the dataset’s usability for machine learning purposes.

This data reduction strategy was primarily used during the initial phase of data analysis and model prototyping in Jupyter notebooks. During this stage, only a subset of the data was utilized for model training.

#### Model training and selection
- **Training**: Models were trained using **scikit-learn**. Three models were evaluated: **Random Forest**, **Logistic Regression**, and **SVM**.
- **Selection**: The best-performing model, **Random Forest** (`RF_model_v1.1.0.pkl`), was selected for deployment based on accuracy and other performance metrics.

#### Deployment
- **Model deployment**: The model is saved in a .pkl file and loaded into a Flask application for prediction.
- **Configuration**: Environment variables (`MODEL_PATH`, `COLUMNS_PATH`, `SCALER_PATH`, `MONGO_URL`) are used to configure paths and database connections.

#### Monitoring and maintenance
- **Health checks**: A health check endpoint (`/health_check`) is provided to monitor the status of the API.
- **Logging**: Logs are managed using Python’s logging module, ensuring all activities are logged for monitoring and debugging purposes.
- **Alerting**: Notifications are sent to Discord and Telegram when an attack is detected.

---

*Citation: E. C. P. Neto, S. Dadkhah, R. Ferreira, A. Zohourian, R. Lu, A. A. Ghorbani. "[CICIoT2023: A real-time dataset and benchmark for large-scale attacks in IoT environment](https://www.mdpi.com/1424-8220/23/13/5941)," Sensor (2023) – (submitted to Journal of Sensors).*

---
