# Description

In Alumio, go to **"Commercetools - Fetch - Product types & Attributes"**

We need to get the current product types from CommerceTools before we send the product types to check either we need to create or update the product types.

<img width="1189" height="533" alt="image" src="https://github.com/user-attachments/assets/4ce7c68c-06cf-4f6c-9ae1-3b8c6e0b49fd" />

To do so, we use the Incoming **"Commercetools - Fetch - Product types & Attributes"** to get data from CommerceTools Server. 

There some transformer inside this Incoming to save the data:
1. CommerceTools - Update Storage - Product type.
2. Commercetools - Fetch - Product Types & Attributes - Save to Storage.

### CommerceTools - Update Storage - Product type
* This transformer will save the product types data inside Alumio storage for sending the product types.

### Commercetools - Fetch - Product Types & Attributes - Save to Storage
* This transformer will save the product types data inside Alumio storage for sendint the product.