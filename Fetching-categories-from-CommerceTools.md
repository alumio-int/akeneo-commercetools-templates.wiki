# Description

In Alumio, go to **"CommerceTools - Fetch - Categories"**

We need to get the current categories from CommerceTools before we send the product types to check either we need to create or update the product types.

<img width="1189" height="533" alt="image" src="https://github.com/user-attachments/assets/7ec9eb8f-df95-4bf1-9044-9f40517ad8fc" />

To do so, we use the Incoming **"CommerceTools - Fetch - Categories"** to get data from CommerceTools Server. 

There some transformer inside this Incoming to save the data:
1. CommerceTools - Update Storage - Category.

### CommerceTools - Update Storage - Category
* This transformer will save the category data inside Alumio storage for sending the categories.