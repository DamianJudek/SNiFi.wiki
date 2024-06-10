# SNiFi Wiki

The SNiFi project responds to a clear market need by providing easy-to-use software for monitoring and securing home networks and small and medium-sized networks. Nowadays, where most network solutions are aimed at companies and require advanced technical knowledge, SNiFi stands out for its ease of use. Its main goal is to ensure network security by monitoring network traffic, detecting unusual activities and notifying them at the right time. The target group of the project are users of home or small and medium-sized networks for whom broadly understood security issues play an important role. The product is aimed primarily at people who do not have specialized IT knowledge. The project brings added value by reducing network downtime, improving its efficiency and providing support that was previously only available to large enterprises.


![main panel](https://github.com/DamianJudek/SNiFi/assets/69302238/b5dd9db6-b8f9-40f0-ba2b-10b913c0aa94)

## User documentation

There is user documentation intended to explain the functionality of the SNiFi system. The first steps that need to be taken are to connect the device to the WiFi network in which it is to operate. There is user documentation intended to explain the functionality of the SNiFi system. The first steps that need to be taken are to connect the device to the WiFi network in which it is to operate. Then enter the browser and enter the address _localhost:80_ in the search bar.

<img width="475" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/ac499d80-21c1-48d7-8b18-bbea065e788a">

We will see the SNiFi system management panel as below. The individual modules will be explained below.

<img width="1799" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/2952250e-516b-48d7-85d1-a36a34caf822">

### DNS queries statistics

The purpose of this component is to show current statistics on blocked traffic to suspicious domains. The first column called **Protection** informs us about the current state of the DNS scanning module. Its values ​​are **enabled** and **disabled**. Protection can be turned on or off in the settings, more information can be found in the Settings section

<img width="1799" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/333709d8-c578-4f20-8158-fed74701a846">

The **Period** column informs about the operating time of the DNS module (in number of days). Then, in the **Queries** column there is the number of queries to DNS domains that were intercepted by the module. **Blocked queries** tells you how many of these queries were classified as suspicious and blocked. The **Blocked (%)** column shows what percentage of the total communication is blocked. The last column called **Rules** informs how many rules for blocking suspicious DNS domains are active. Rules are updated at intervals of 5 minutes

### Connected devices

The purpose of this component is to inform the user about available devices on the network. Here you can find information such as device name, mac address, network connection status, and availability for the last 10 network scans.

<img width="798" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/40a90a3e-02e6-4d13-98a5-048b47b6e3d7">

If a new device appears on the network you will be notified via the channels you have defined. A new entry with the device will appear in the Connected devices list. It will be marked with a **new** label in the upper left corner as below.

<img width="765" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/4d6aab85-2cad-4c46-b6f4-aa3a7b0f5744">

After clicking the button in the verified column, the device will be added to the known devices group and the **new** label will disappear. If you do not recognise this device, we recommend clicking the button in the **blocked** column, which will cut off this device's access to the network. After turning off network access, the device will change its status to "blocked". By hovering the cursor over a particular line in the availability column, we can see what the device's status was like for the last 10 scans. Information about the scan date will appear below. A gray dash means that the device was turned off at that time, a red dash means that the device was locked, and a green dash means that the device had access to the network and was online.

<img width="765" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/91bbb95a-7942-45dc-8ba3-dcbb27a7be8f">

If the device list is being refreshed, you will see a loading icon as below.

<img width="563" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/c38dd95e-8650-4624-a619-5dedb54116cc">

### Manual scan box

The purpose of this component is to be able to perform manual batch scanning of packets captured by devices such as wireshark. This package will be analysed by the AI ​​system.


<img width="587" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/b39a17d2-c364-43c2-a50d-cf9c3680810b">


Component accepts files with the `.pcap` extension with a maximum size of **15MB**. The file can be sent by clicking the `choose file` button or using the convenient drag and drop mechanism. If you select a file that does not match the extension or is too large, an error message will be displayed.


<img width="587" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/f4ef2d9e-0fcb-41fa-b857-e15e219b5ef3">


After selecting the correct file that meets the requirements, the name of the selected file will appear in the upper part of the component, the button will change color and the scanning option will be enabled.


<img width="587" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/f2233467-0506-4cc2-a5fe-e1c516cf91e7">


Scanning the file takes approximately 30 seconds. During this time, appropriate information will be displayed that the file is being processed.


<img width="587" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/5f4372dd-9f29-42bb-880d-9a6a8e40cb78">


If the file is classified by the AI ​​model as an attack, a red prompt will be displayed. The number of scanned packets and the percentage indicating the probability with which we believe that it is an attack/not an attack will be shown.


<img width="587" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/39208c68-d40a-41f9-9cca-dcf14c65c303">


Accordingly, if the scanned packets appear to be standard traffic, a green prompt will be displayed. At this point you can also click the **Scan other file** button to start scanning other files


<img width="643" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/9c3b0fe5-f967-4dcd-8184-04fed39dee32">



### DNS blocked list

This section is used to display which domains have been detected by our software and blocked.

<img width="1321" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/2a52cb4a-184a-4697-8c87-d8a5803266e9">

### Notifications 

An important element of the SNiFi software is the notification module. In the upper right corner of the application there is a flag icon that indicates whether and how many notifications have been delivered. After clicking the icon, we will be redirected to a page where we can check notifications

<img width="1796" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/9d1f40f3-f032-477b-aba4-fcd663b31c50">

The notifications page is divided into two parts. The **new** part contains previously unread notifications. The elements of this list have an additional **ok** button, clicking which is tantamount to reading and familiarizing yourself with the notification. After clicking the button, the notification will be moved to the **old** section, where previously read notifications are located.

The notification consists of several key elements. The notification type is in the top left corner. The type of notification indicating the detection of a new, previously unknown device in the network is presented below. To the right of the type is the notification date. The number of red stars indicates the level of threat. It is defined on a scale from 1 to 5. Below are the MAC and IP addresses of the device they concern. At the very bottom we can read the description of the alert.

<img width="424" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/cca2c05b-f1ea-416d-ab54-82c9bb223411">

We distinguish four types of notifications
* new device detection
* changing the address of one of the devices
* device disappearing from the network
* DNS query blocking

### Settings
#### Integrations

In this section you can integrate the SNiFi notification module with platforms such as Discord and Telegram. At the very beginning, after entering the integration settings view, you will see empty input fields. The button in the lower right corner of the page is disabled. If you change any polish, it will go into active mode and change its color to a brighter one.

![image](https://github.com/DamianJudek/SNiFi/assets/69302238/e1a27e00-23e2-42d4-8962-07bab21fae95)

##### Discord

In order to configure notifications to the Discord application, you need to provide the webhook url in the Discord integration layer. To obtain it, you must first create your own Discord server. Its creation is very simple and only takes a few minutes. You can refer to the Discord [documentation](https://discord.com/blog/starting-your-first-discord-server) when creating a new server. When creating the server, name it according to your preferences, e.g. "SNiFi home alerts". After creating the server, go to the server settings, then to the integrations tab and create a new webhook. Copy it and enter it in the SNiFi application. From now on you can enjoy notifications in the Discord app!


![image](https://github.com/DamianJudek/SNiFi/assets/69302238/7dcc5d4b-87ea-48a5-8ea7-5036d946ce47)


##### Telegram
The SNiFi system also offers integration with the Telegram messenger. In its case, configuration is simple but requires a little more work on your part. To configure alerts in the Telegram application, you must provide us with chat_id and bot token. To create your own bot, please use these step-by-step [instructions](https://sarafian.github.io/low-code/2020/03/24/create-private-telegram-chatbot.html).

#### DNS tab

In this part of the settings you can enable or disable detection of queries to suspicious DNS domains. By default, protection is enabled, indicated by the green inscription enabled.

![image](https://github.com/DamianJudek/SNiFi/assets/69302238/e61c75fe-313a-458c-99fb-7e935e579209)

If for some reason you decide to turn off protection, click the switch on the right. You should see a warning at the top of the screen that protection has been disabled. The inscription behind Protections is: will change to the yellow disabled inscription.

![image](https://github.com/DamianJudek/SNiFi/assets/69302238/965b5b06-c95a-44c6-bd93-3e882e5bd604)



## Maintenance documentation
### Frontend

#### Libraries

List of libraries and technologies used in SNiFi with their versions:

* React 18.2.0
* Material UI 5.15.16
* React Router DOM 6.23.3
* React Drag and Drop Files 2.3.10
* Styled Components 6.1.9
* Typescript 5.2.2
* Eslint 8.57.0
* Prettier 3.2.5

#### Folder structure 

To create the frontend, we used **React** in combination with **Vite** which is a build tool that aims to provide a faster and leaner development experience for modern web projects. The project structure was based on the Vite + React + TS template and looks as follows. 

```
├── .vite
├── dist
├── node_modules
├── public
├── src
│   ├── assets
│   │   ├── fonts
│   │   ├── icons
│   ├── components
│   │   ├── *.tsx
│   │   ├── *.styled.ts
│   │   ├── *.interface.ts
│   ├── hooks
│   │   ├── *.tsx
│   ├── routes
│   │   ├── *.tsx
│   │   ├── **/*.styled.ts
│   ├── styles
│   │   ├── theme
│   │   ├── *.ts
│   ├── utils
│   │   ├── *.ts
│   ├── api.ts
│   ├── App.tsx
│   ├── main.tsx
├── .dockerignore
├── index.html
├── package-lock.json
├── package.json
├── package-lock.json
├── README.md
├── tsconfig.json
├── tsconfig.node.json
└── vite.config.ts
```

#### Workflow of creating a component

Each component is located in a separate folder under the path _component/_. By default, there are 4 types of files in the folder.

 * The first one with the `.tsx` extension is the main component code. The entire part of logic in which we define the behavior of the component and what it is responsible for.
 * The second one with the extension `.styled.ts` is a file that is responsible for defining the visual side of the component. Styled Components, one of the CSS in JS libraries, was used for this purpose.
 * The third type of extension is `.interface.ts` in which we define the data model on which the component works. Here we define, for example, 'props' that the component accepts
 * The fourth additional one is `.functions.ts`, which contains auxiliary functions that only make sense to exist in the context of a given component. In other words, if there is no point in separating them into folder utils

<img width="244" alt="image" src="https://github.com/DamianJudek/SNiFi/assets/69302238/f0f0abc1-bc9a-4682-866e-49dd2c6f7922">

#### Theming

In order to ensure the consistency of the application's appearance, a globally available theme object was created, available for visual components in `.styled.ts `files. The theme object includes:
* fonts
  - Inter
  - Roboto
  - Icomoon
* font weights
* color palette
* spacings

**Example:**
```
export const Info = styled.div`
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-left: ${({ theme }) => theme.spacing.small};
`;
```

#### Icons

To conveniently manage icons, we used the **Icomoon** platform. It allows you to save icons as a font. Thanks to this, we are able to manipulate the color, size and spacing of icons from the code level. All this without having to modify the icon each time in dedicated tools such as **Inkscape**. The icon file is located in the folder _fonts/icons/icomoon.ttf_. To use the icon, simply import a file such as a regular font in the `index.html` file. To add new icons to the collection, go to _https://icomoon.io/_, upload the previous `icomoon.ttf` file and the new icons. The application will generate a new font file for us.

To use the icon in the code, we created the `Icon` component. It takes a parameter called `name` to which we must pass the name of the icon we want to display

**Usage example:**

```
    <Icon name="settings" />
```

#### Typography

In order to maintain the consistency of text styling in the application, an auxiliary file was created in styled components called `typography.ts`. It defines the appearance of all texts in the application. In order to use ready-made functions providing styles, import the `typography.ts` file in the component and select a particular function from it.

**Example:**

```
import { H3 } from "../../styles/typography";

export const Title = styled.h2`
  ${H3};
  text-align: left;
  margin: 0 0 ${({ theme }) => theme.spacing.small} 0;
`;
```

#### API integration

In order to keep the code clean, the logic of retrieving data from the API has been separated from the component logic. All functions for interacting with the API are located in the `api.ts` file

**Example:**

```
export const getPredictStatus = async (scanId: string) =>
  fetch(`${mlBase}/predict/${scanId}`, {
    method: "GET",
  });
```

#### Views

To create views in the application, we used **React Router DOM**. This is a library that allows you to manage routing in React applications. Routing is the process of deciding which part of your application should be rendered based on the current URL. React Router DOM provides the tools and components to accomplish this task, allowing you to create complex applications with multiple views and paths.

The frontend application consists of 4 basic views. All views were imported in the `RouterContainer.tsx` file. In case of further development of the application, this is an ideal place to add additional views.

**Adding new route:**

```
const RouterContainer = () => {
  return (
    <>
      <BrowserRouter>
        <Header />
        <Layout>
          <Routes>
            <Route path="/" element={<Home />} />
            <Route path="design" element={<Design />} />
            <Route path="settings" element={<Settings />} />
            <Route path="notifications" element={<Notifications />} />
            {/* You can add new route here */}
          </Routes>
        </Layout>
      </BrowserRouter>
    </>
  );
};
```

For application development purposes, the `/design` path has been added. Most of the components are provided for presentation and familiarization with the values ​​they assume.

![image](https://github.com/DamianJudek/SNiFi/assets/69302238/02c9aed3-0735-4e37-95f4-98e82be07e95)



### Backend

The backend of SNiFi is built using Flask and provides a RESTful API for network traffic monitoring and management. The backend handles network discovery scans, device updates, DNS statistics, and integrations for notifications.

#### Folder Structure
```
├── daemon
│   ├── device_daemon.py
│   ├── discovery_daemon.py
│   ├── notification_daemon.py
├── schedulers
│   ├── scheduler_manager.py
├── util
│   ├── iputil.py
├── app.py
├── requirements.txt
└── README.md
```
#### Dependencies
Dependencies for the backend are listed in the requirements.txt file. They include:

Flask
Flask-RESTful
Flask-CORS
Flasgger
pymongo
AdGuardHome
python-nmap

Also backend service is dependant on Mongo Database. And optionally extended with AdguardHome service for DNS proxy functionality.

#### Logs and api docs

By default logging is configured at the DEBUG level to capture detailed information about the application's operation. 

The Swagger documentation is integrated to provide an interactive API documentation interface and is available on `/apidocs/index.html` route.

#### Features
 
##### Network Scans
The Scans and ScanResult resources provide endpoints to retrieve scan details and results. The StartDiscovery resource starts a comprehensive scan of a network. Results are being used to track devices behaviors that may change in case of possible network threat. 

##### DNS Protection
The Protection, DnsStats, and DnsQueries resources manage DNS protection and provide DNS statistics. The optional service AdguardHome is required to run this feature.

##### Notifications and Integrations
The Integrations and Notifications resources handle integration configurations and notifications. Currently Discord and Telegram are being supported with possible expansion to other messaging services.

#### Technical details

In order to work with and extend functionality of SNiFi backend service, one must understand the basic principles of application inner workings.

##### Adding Resources to the API
Routes for all endpoints are declared in app.py file. You can add endpoint by creating your resource and passing it to appropriate route just like any other endpoint shown below:

```python
api.add_resource(Devices, '/devices')
api.add_resource(StartDiscovery, '/start_discovery')
api.add_resource(Scans, '/scans')
api.add_resource(ScanResult, '/scan_result/<string:scan_id>')
api.add_resource(UpdateDevice, '/device/<string:mac_addr>/update')

api.add_resource(Protection, '/protection')
api.add_resource(DnsStats, '/dns_stats')
api.add_resource(DnsQueries, '/dns_queries')

api.add_resource(Integrations, '/integrations')

api.add_resource(Notifications, '/notifications')
api.add_resource(NotificationSeen, '/notification_seen/<string:uid>')

api.add_resource(HealthCheck, '/health_check')
```

#### Starting the Server
The server is started with the specified port. By default it is 5000. Make sure that ports form this and other services don't collide with each other.

### Network traffic classifier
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
- **Handling class imbalance**: The dataset exhibited class imbalance, with significantly more attack instances compared to benign instances. To address this, Synthetic Minority Over-sampling Technique (SMOTE) was applied to generate synthetic samples for the minority class (benign).
- **Selection**: The best-performing model, **Random Forest** (`RF_model_v1.1.0.pkl`), was selected for deployment based on accuracy and other performance metrics.

#### Metrics
The following metrics were used to evaluate model performance:
- **Accuracy**: The proportion of true results (both true positives and true negatives) among the total number of cases examined.
- **Precision**: The proportion of true positives among the total number of positive predictions.
- **Recall**: The proportion of true positives identified correctly among all actual positives.
- **F1 Score**: The harmonic mean of precision and recall, providing a balance between the two.
- **Confusion Matrix**: A summary of prediction results on a classification problem, showing the number of true positives, true negatives, false positives, and false negatives.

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

## Architecture

The SNiFi architecture consists of two devices connected to each other. For the purposes of the project and the complexity of the AI ​​model, we used RaspberryPi version 4. It has 4GB of RAM and a quad-core processor clocked at 1.8 GHz. We connected the Alfa Networks AWUS036ACS WiFi adapter to RaspberryPi. It supports package injection for sending deauthorization packets. The whole thing is delivered in an elegant housing as shown in the picture below.

![SNiFi device](https://github.com/DamianJudek/SNiFi/assets/69302238/f4ef4ab5-7a49-4b03-9214-20c51782560d)

### Physical architecture

The physical architecture consists of the device mentioned above. After connecting to the WiFi network and turning it on, it is basically ready to work. All you need to do is configure the notification method.

![PhysicalArchitecture](https://github.com/DamianJudek/SNiFi/assets/69302238/d0799289-4afb-435b-a756-8cf0ca9dc85d)


### Software architecture

![SoftwareArchitecture](https://github.com/DamianJudek/SNiFi/assets/69302238/9c32da58-e0e2-4047-b812-c301c43966ab)
