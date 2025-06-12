# Description
In the Incoming section of data synchronization from the Alumio schema to the Commercetools system, for the first run, minimal setup is required. The key configuration to adjust is to make sure that the delta storage was empty inside this transformer "Akeneo - Filter - Simple Product".

* Navigate to Incoming and locate the  **“Akeneo - Fetch - Simple products or products without parent”** configuration.

* Open the transformer inside the incoming configurations "Akeneo - Filter - Simple Product".

![image](https://github.com/user-attachments/assets/861ef5a5-8cc6-4220-a205-41c0111072c8)

* Go to the storage “Akeneo - Filter - Simple Products”.

* At the top right "..." button, select "Empty storage".

![image](https://github.com/user-attachments/assets/5087f037-329e-4d42-848b-a5a99f3f6cbc)

You only need to empty storage if this is the first sync of all products from Akeneo to Commercetools.