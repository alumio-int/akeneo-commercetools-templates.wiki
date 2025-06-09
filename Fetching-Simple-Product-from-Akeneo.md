# Description 

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Simple products or products without parent"**.

There some products data without product model in Akeneo.
This will become a simple product for other system

### Akeneo - Prepare convert - Values - To localizations and custom attributes

  * This transformer will convert localizations data from Akeneo.
  * Akeneo giving us some localizations that look like this

<img width="444" alt="Screenshot 2025-02-07 at 15 15 42" src="https://github.com/user-attachments/assets/1ef543cb-5927-448c-bf89-3020c3e21d9b" />


  * As this structure is not friendly to Shopify we need to convert them to a more workable structure, that is why we use this transformer to transform it into this instead

<img width="445" alt="Screenshot 2025-02-07 at 15 41 53" src="https://github.com/user-attachments/assets/656649b8-bd55-4fd5-9959-073882eec9a6" />

### Akeneo - Prepare Convert - Localizations filter
  * We use this transformer to only allow any localization with channel code in **"eCommerce"**, if it has channel code.
  * If you need other channel code please add the value in the Node Filter.

![image](https://github.com/user-attachments/assets/e3a6fa06-20ef-41d2-aa3a-9a0b2c01d9cf)

### Akeneo - Prepare convert - Product and product model - Categories to Alumio Base

  * This transformer will convert categories data from Akeneo.
  * Akeneo giving us some categories that look like this

<img width="134" alt="Screenshot 2025-02-07 at 15 56 51" src="https://github.com/user-attachments/assets/3fe55bc1-877a-4ec0-8414-02d8f9d48ff8" />

  * As this structure is not friendly to Shopify we need to convert them to a more workable structure, that is why we use this transformer to transform it into this instead

<img width="207" alt="Screenshot 2025-02-07 at 15 57 46" src="https://github.com/user-attachments/assets/2da0495b-4e56-4609-aeaf-34a921b59142" />

### Akeneo - Prepare convert - Product and product model - Prices to Alumio Base

  * This transformer will convert prices data from Akeneo.
  * Akeneo giving us some prices that look like this

<img width="205" alt="Screenshot 2025-02-07 at 16 40 31" src="https://github.com/user-attachments/assets/2a28faa4-b30c-4a49-95f2-02cdbe340701" />

  * As this structure is not friendly to Shopify we need to convert them to a more workable structure, that is why we use this transformer to transform it into this instead

<img width="275" alt="Screenshot 2025-02-07 at 16 41 27" src="https://github.com/user-attachments/assets/7ac8fb23-1a38-4466-97f9-1a5df470d9fb" />

### Akeneo - Convert - Product - To Alumio Base product

  * This transformer will convert Akeneo product data into Alumio base product data.
  * Example of the Alumio base product data is looked like

<img width="275" alt="Screenshot 2025-02-07 at 16 45 27" src="https://github.com/user-attachments/assets/c7cadeb6-c811-4a4b-85fb-79f086428d3b" />

### Akeneo - Convert - Alumio Base Product - To Alumio Base Product Model with variants
  * This transformer will copy the Alumio base product data into Alumio base product model with variant.
  * We add the variant code with **"-1"** to avoid data duplication.
  * Example of the structure is look like this

![image](https://github.com/user-attachments/assets/97079038-96c1-45e6-818d-2583a5ceaab6)

### Akeneo - Filter - Simple Product
  * We use this transformer to filter previously created into task simple product to avoid duplication.