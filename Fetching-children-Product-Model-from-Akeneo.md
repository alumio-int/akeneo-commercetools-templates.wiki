# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Product Models with parent"**.

After we got the parent and the variant for a product model this is the time fetch children product model.
This Incoming well get the product model with parent to become a children product model.
This Incoming will not create any task but will update the storage of the parent at **"Alumio - Product Model Parent - Alumio Base Product Model"** with children product model data in Alumio base product model.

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

### Akeneo - Convert - Product Model - To Alumio Base Product Model
  * This transformer will convert Akeneo product model data into Alumio base product model data.
  * Example of the Alumio base product model data is looked like

![image](https://github.com/user-attachments/assets/158648bc-2927-4320-8461-93d16139d8ac)

### Alumio - Fetch storage - Alumio Base Product Model attach variants
  * This transformer will fetch the data of variant that was created from the Incoming **"Akeneo - Fetch - Products with parent"** and attach it as a variants to the Alumio base product model.

![image](https://github.com/user-attachments/assets/c2c14baf-1eb2-41ae-a3e8-dca90b6f4525)

### Akeneo - Filter and prepare update storage - Filter for product model without variants and update parent
  * This transformer will filter product model without variant and will update the parent if not filtered.

![image](https://github.com/user-attachments/assets/8280521c-7227-45f7-945a-950fd9339be3)

### Akeneo - Update storage - Alumio Base Product Model update children
 * This transformer will update the parent product model inside the storage **"Alumio - Product Model Parent - Alumio Base Product Model"** with the product model provided in the data.