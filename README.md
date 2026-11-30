# AI-Based Predictive Maintenance

Final project for the Building AI course

## Summary

This project aims to use artificial intelligence to detect early signs of failure in industrial electric motors. By analysing sensor data, the system could help prevent unexpected breakdowns, reduce maintenance costs, and improve production reliability.

## Background

Electric motors are widely used in factories, conveyor systems, pumps, and automated production lines. When a motor suddenly fails, it can interrupt the entire production process and cause additional costs for the company.

Traditional maintenance is often carried out at regular intervals or after a machine has already failed. However, these methods may not always identify problems early enough.

This project aims to address the following problems:

* Unexpected machine breakdowns.
* Unplanned production downtime.
* High maintenance and repair costs.
* Difficulty in detecting early signs of motor failure.
* Unnecessary maintenance when equipment is still in good condition.

As an Electrical Engineering and Automation student, I am interested in how AI can be combined with sensors and industrial control systems. I chose this topic because predictive maintenance is a practical application of AI that is directly related to my field of study.

## How is it used?

The system would collect operating data from sensors installed on industrial electric motors. The collected data would be processed and analysed using a machine learning model to identify unusual operating conditions.

The system would work as follows:

1. Sensors collect data such as temperature, vibration, electrical current, and rotational speed.
2. A PLC or an industrial data acquisition system collects and transfers the sensor data.
3. The data is prepared and analysed by a machine learning model.
4. The model estimates whether the motor is operating normally or showing signs of a possible failure.
5. The results are displayed on a monitoring dashboard.
6. If an unusual condition is detected, the system sends a warning to the maintenance team.
7. Maintenance personnel inspect the motor and decide whether maintenance is necessary.

The main users would be maintenance technicians, automation engineers, machine operators, and production managers.

The system would be particularly useful in factories where machines operate for long periods and unexpected failures can interrupt production. The interface should be simple, clear, and easy to understand so that users can make decisions quickly.

## Data sources and AI methods

For the initial development, I would use the publicly available [AI4I 2020 Predictive Maintenance Dataset](https://archive.ics.uci.edu/dataset/601/ai4i) from the UCI Machine Learning Repository.

The dataset contains 10,000 synthetic records representing industrial machine operating conditions. It can be used as a starting point for developing and evaluating a machine learning classification model.

In the future, real data could be collected from electric motors using industrial sensors.

| Data type | Purpose |
| --- | --- |
| Temperature | Detect possible overheating |
| Vibration | Identify unusual mechanical behaviour |
| Electrical current | Detect abnormal electrical load |
| Rotational speed | Monitor changes in motor performance |
| Torque | Monitor mechanical load |
| Maintenance history | Identify previous failures and maintenance activities |

Not all these measurements are included in the initial dataset. Additional sensors and real industrial data would be needed to develop a more complete motor monitoring system.

The main AI method would be supervised machine learning. A Random Forest classifier could be used to identify operating conditions associated with machine failures.

The development process would include:

* Collecting and preparing the data.
* Selecting relevant input features.
* Dividing the dataset into training and testing sets.
* Training the machine learning model.
* Evaluating the model using precision, recall, F1-score, and a confusion matrix.
* Improving the model based on the evaluation results.

Python could be used for developing the AI model, together with libraries such as Pandas, NumPy, and Scikit-learn.

Anomaly detection could also be explored to identify unusual motor behaviour when labelled failure data is limited.

## Challenges

Although AI-based predictive maintenance could provide useful information, it also has some limitations.

* The accuracy of the model depends on the quality and amount of available data.
* Industrial failures may occur rarely, making it difficult to collect enough failure examples.
* Sensors may produce incorrect measurements or become damaged.
* Different types of motors and operating environments may require different models.
* False alarms could lead to unnecessary maintenance.
* Undetected failures could result in unexpected breakdowns.
* Installing sensors and developing the system may require additional investment.
* Industrial data must be protected against unauthorised access.

The initial dataset is synthetic, so the model would need to be tested with real motor data before it could be used in an industrial environment.

AI cannot guarantee that every machine failure will be predicted. The system should support maintenance personnel rather than replace their experience and judgement. Existing machine protection and safety systems must remain independent of the AI model.

## What next?

The next step would be to develop a basic machine learning model in Python and evaluate its performance using the available dataset.

After that, I would like to build a small practical prototype using an electric motor, temperature and vibration sensors, and a PLC or another data collection device.

Possible future improvements include:

* Collecting real sensor data from industrial motors.
* Developing a real-time monitoring dashboard.
* Connecting the AI system to a PLC or SCADA system.
* Sending automatic maintenance notifications.
* Identifying different types of motor faults.
* Estimating the remaining useful life of equipment.
* Extending the system to pumps, fans, conveyors, and other industrial machines.

To develop this project further, I would need more knowledge of machine learning, industrial communication, data analysis, sensor technology, and motor fault diagnosis.

I would also benefit from working with maintenance technicians and automation engineers who have practical experience with industrial equipment.

My long-term goal is to combine AI with industrial automation to make maintenance more efficient and improve the reliability of production systems.

## Acknowledgments

* [Building AI](https://buildingai.elementsofai.com/) – University of Helsinki and Reaktor.
* [AI4I 2020 Predictive Maintenance Dataset](https://doi.org/10.24432/C5HS5C) – UCI Machine Learning Repository, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
* [Scikit-learn](https://scikit-learn.org/) – Machine learning tools and documentation.
* My studies in Electrical Engineering and Automation, which inspired the idea of combining artificial intelligence with industrial maintenance.
* ChatGPT – Assistance with brainstorming, organising the project, and improving the English language.
