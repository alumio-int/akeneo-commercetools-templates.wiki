# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Families and Attributes"**

We need to send attribute definitions from Akeneo into CommerceTools, but there is some problem that CommerceTools only able to save an attribute definition inside a product type.
To solve this problem, we get the whole family from Akeneo which has the closest resemblance to the CommerceTools product type. This family will then be filled with the attributes from the Akeneo side.

To do so, we use the Incoming **"Akeneo - Fetch - Families and Attributes"** to get data from Akeneo Server. 

![image](https://github.com/user-attachments/assets/6c267338-765d-4ff9-8d48-97de51885959)

This incoming will create a task inside Alumio with data structured as Alumio base family.
There some transformer inside this Incoming before to process this family:
1. Akeneo - Fetch and convert - Family attributes into Alumio Base attributes.
2. Akeneo - Filter previous - Category.
