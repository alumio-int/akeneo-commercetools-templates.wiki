# Description

In the Route "Synchronize Products - Akeneo to CommerceTools", There is nothing to setup for Route. Everything will be automatically converted from Alumio Base Product schema to CommerceTools Product schema.

## List of Transformers

There're quite a list of transformers that used for the Incoming and Outgoing part. You can check table below to see the descriptions and the purpose of the transformers.

### Transformers in the Incoming 

| Name | Description |
| ------------- | ------------- |
| Transformer: Akeneo to CommerceTools - Products - Filter By Previous storage entities | Transformer to filter the previous stored entities Akeneo Products. |

### Transformers in the Outgoing 

| Name | Description |
| ------------- | ------------- |
| Transformers: Akeneo to CommerceTools Products - Build variants for Alumio Base Simple Product  | Transformer to build variants for simple products |
| Transformers: CommerceTools - Product - Convert from Alumio Base Product - Conditional - Base Mapping  | This Transformer Checks Whether the product retrieved has children or not before mapping. |
| CommerceTools - Send - Poducts (Multiple)  | Send the Products into Commercetools (Wrapper) when there're childrens in Akeneo product |
