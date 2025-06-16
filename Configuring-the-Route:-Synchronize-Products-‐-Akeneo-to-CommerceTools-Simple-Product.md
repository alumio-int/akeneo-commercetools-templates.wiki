# Description

In the Route "Synchronize Products ‐ Akeneo to CommerceTools Simple Product", There is nothing to setup for Route. Everything will be automatically converted from Alumio Base Product schema to CommerceTools Product schema.

## List of Transformers

There're quite a list of transformers that used for the Incoming and Outgoing part. You can check table below to see the descriptions and the purpose of the transformers.

### Transformers in the Incoming 

| Name | Description |
| ------------- | ------------- |
| Transformer: Akeneo - Prepare convert - Values - To localizations and custom attributes | This transformer will convert localizations data from Akeneo. |
| Transformer: Akeneo - Prepare Convert - Localizations filter | We use this transformer to only allow any localization with channel code in "eCommerce", if it has channel code. |
| Transformer: Akeneo - Prepare convert - Product and product model - Categories to Alumio Base | Akeneo - Prepare convert - Product and product model - Categories to Alumio Base. |
| Transformer: Akeneo - Prepare convert - Product and product model - Prices to Alumio Base | Akeneo - Prepare convert - Product and product model - Prices to Alumio Base. |
| Transformer: Akeneo - Convert - Product - To Alumio Base product | This transformer will convert Akeneo product data into Alumio base product data. |
| Transformer: Akeneo - Filter - Simple Product | We use this transformer to filter previously created into task simple product to avoid duplication. |

### Transformers in the Outgoing 

| Name | Description |
| ------------- | ------------- |
| Transformers: Akeneo to CommerceTools Products - Build variants for Alumio Base Simple Product  | Transformer to build variants for simple products |
| Transformers: CommerceTools - Product - Convert from Alumio Base Product - Conditional - Base Mapping  | This Transformer Checks Whether the product retrieved has children or not before mapping. |
| CommerceTools - Send - Poducts (Multiple)  | Send the Products into CommerceTools (Wrapper) when there're childrens in Akeneo product |
