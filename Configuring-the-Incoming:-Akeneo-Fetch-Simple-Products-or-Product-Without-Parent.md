# Description
In the Incoming section of data synchronization from the Alumio schema to the CommerceTools system, for the first run, minimal setup is required. The key configuration to adjust is to make sure that the delta storage was empty inside this transformer "Akeneo - Filter - Simple Product".

* Navigate to Incoming and locate the  **“Akeneo - Fetch - Simple products or products without parent”** configuration.

* Open the transformer inside the incoming configurations "Akeneo - Filter - Simple Product".

![image](https://github.com/user-attachments/assets/dc28e56c-02b5-4702-98f2-9fc958104f8a)

* Go to the storage “Akeneo - Filter - Simple Products”.

* At the top right "..." button, select "Empty storage".

![image](https://github.com/user-attachments/assets/5087f037-329e-4d42-848b-a5a99f3f6cbc)

You only need to empty storage if this is the first sync of all products from Akeneo to CommerceTools.