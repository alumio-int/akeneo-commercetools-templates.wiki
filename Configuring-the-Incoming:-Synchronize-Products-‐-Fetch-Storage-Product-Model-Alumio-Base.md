# Description
In the Incoming section of data synchronization from the Alumio schema to the CommerceTools system, for the first run, minimal setup is required. The key configuration to adjust is to make sure that the delta storage was empty inside this transformer "Akeneo to CommerceTools - Products - FIlter By Previous storage entities".

* Navigate to Incoming and locate the  **“Synchronize Products - Akeneo to CommerceTools - Fetch Storage Product Model Alumio Base”** configuration.

* Open the transformer inside the incoming configurations "Akeneo to CommerceTools - Products - Filter By Previous storage entities".

![image](https://github.com/user-attachments/assets/861ef5a5-8cc6-4220-a205-41c0111072c8)

* Go to the storage “Akeneo to CommerceTools - Products - Delta Storage”.

* At the top right "..." button, select "Empty storage".

![image](https://github.com/user-attachments/assets/5087f037-329e-4d42-848b-a5a99f3f6cbc)

You only need to empty storage if this is the first sync of all products from Akeneo to CommerceTools.