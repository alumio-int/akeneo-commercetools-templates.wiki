# Description

This section will explain how to properly sync all categories from Akeneo into CommerceTools System.
The step to do this is by:
1. [Fetching categories from Akeneo](https://github.com/alumio-int/akeneo-commercetools-templates/wiki/Fetching-categories-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Categories"**.
2. [Fetching categories from CommerceTools](https://github.com/alumio-int/akeneo-commercetools-templates/wiki/Fetching-categories-from-CommerceTools) by running the Incoming **"CommerceTools - Fetch - Categories"**.
3. [Sending category into CommerceTools](https://github.com/alumio-int/akeneo-commercetools-templates/wiki/Sending-categories-to-CommerceTools) by running the Route **"Akeneo Synchronize Categories to CommerceTools"** and the Outgoing **"CommerceTools - Send - Category"**.

You can make this automatically using scheduler in [Automatic categories synchronization setup
](https://github.com/alumio-int/akeneo-commercetools-templates/wiki/Automatic-categories-synchronization-setup).

The data flow between systems is as follows:
* A category created or updated inside the  Akeneo system. (Settings -> Categories)
* Alumio catches the change from the Incoming **"Akeneo - Fetch - Categories"** and creates a task.
* Alumio processed the task data to be suited to CommerceTools using the Outgoing **"CommerceTools - Send - Category"**.
* The data is further sent into CommerceTools as category. (Categories -> Category list)

An example about the payload to CommerceTools looks like this
![image](https://github.com/user-attachments/assets/bdc634ff-01f6-4af2-b9ad-d51436645206)
