# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Categories"**.

We need to get all categories from Akeneo system to ensure the parent children relation can be sent in the right order.
To do so, we use an Incoming **"Akeneo - Fetch - Categories"** to get data from Akeneo Server. 

![image](https://github.com/user-attachments/assets/903da805-80db-4507-a1ba-537c5efb5a77)

This incoming will create a task inside Alumio with data structured as Alumio base categories.
There some transformer inside this Incoming before to process the category:
1. Akeneo - Prepare convert category - Labels - To localizations.
2. Akeneo - Convert - Category - To Alumio Base.
3. Akeneo - Filter - Category.


### Akeneo - Prepare convert category - Labels - To localizations
  * This is the transformer to convert labels data from Akeneo.
  * Akeneo giving us some labels look like this

<img width="196" alt="Screenshot 2025-01-31 at 14 25 01" src="https://github.com/user-attachments/assets/a36f48c6-924c-45c7-8e62-08b26cb42fbc" />

  * As this structure is not friendly to CommerceTools we need to convert them to a more workable structure, that is why we use this transformer to transform it into this instead

<img width="205" alt="Screenshot 2025-01-31 at 14 33 22" src="https://github.com/user-attachments/assets/5cacba4b-8fa8-4ba2-b652-dc8a71578722" />

  * You can determine the root category you want to send to CommerceTools by filling the Environment Variable AKENEO_ROOT_CATEGORY, you can also empty this to send all categories inside Akeneo

### Akeneo - Convert - Category - To Alumio Base
  * This is the transformer to convert the whole category data into Alumio Base data.
  * Example of the Alumio base category is looked like 

<img width="258" alt="Screenshot 2025-01-31 at 18 56 25" src="https://github.com/user-attachments/assets/5dae03c9-9948-4a30-ad4d-82d034049215" />

### Akeneo - Filter - Category
  * We use this transformer to filter previously created into task categories to avoid duplication.

<img width="1016" alt="Screenshot 2025-01-31 at 19 00 51" src="https://github.com/user-attachments/assets/a02a2ae0-02c4-4f25-ba52-912423c0c514" />

  * So, if there a need to recreate a task please remove the entity first from the storage **"Akeneo - Filter - Categories"**.