# Description
This guide provides step-by-step instructions on exporting the Akeneo-CommerceTools Template in Alumio.

# Guide

* Log in to your Alumio dashboard.

* Navigate to **Integrations > Schedulers**.

![image](https://github.com/user-attachments/assets/4c5ad4a7-3650-4f71-8450-1d7deaab39df)

* Pick up Scheduler for export. Currently, 8 Schedulers can be exported, as displayed below.

![image](https://github.com/user-attachments/assets/ba6ac293-d77f-4566-a328-e28de48d56d5)

* You can export single or multiple Scheduler. 

1. For a single Scheduler, navigate to one of the configurations in **Scheduler > … (Three dots on the top right) > Export.**

![image](https://github.com/user-attachments/assets/182f5f7b-c828-4e20-aaf3-732d3553c6b2)

2. To export multiple Schedulers,  mark checkbox **Scheduler > Export (top right).**

![image](https://github.com/user-attachments/assets/7f21583e-73f3-4222-8763-334b18ec3951)

* A .ndjson file will be downloaded.

![image](https://github.com/user-attachments/assets/9f0e9275-ccf1-4f82-918f-ca5dab783262)

**Note: The values under "System > Environment Variable" are not included when exporting and must be entered manually. These variables are required because they are used in the HTTP (API) Client.**

* You can find the Environment Variable used in **Connections > HTTP (API) Client.**
* Here is the list of HTTP (API) Clients used.

![image](https://github.com/user-attachments/assets/077c8eb9-1464-4220-8d5b-f888ff643987)

* Here is the list of Environment Variables used,  you can create it on **System > Environment Variables.**

![image](https://github.com/user-attachments/assets/33c73d37-23e1-4ec8-bdbb-455112854306)
