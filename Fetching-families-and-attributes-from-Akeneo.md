# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Families and Attributes"**

We need to send attribute definitions from Akeneo into CommerceTools, but there is some problem that CommerceTools only able to save an attribute definition inside a product type.
To solve this problem, we get the whole family from Akeneo which has the closest resemblance to the CommerceTools product type. This family will then be filled with the attributes from the Akeneo side.

To do so, we use the Incoming **"Akeneo - Fetch - Families and Attributes"** to get data from Akeneo Server. 

![image](https://github.com/user-attachments/assets/6c267338-765d-4ff9-8d48-97de51885959)

This incoming will create a task inside Alumio with data structured as Alumio base family.
There some transformer inside this Incoming before to process this family:
1. Akeneo - Fetch and convert - Family attributes into Alumio Base attributes.
2. Akeneo - Filter previous - Family.

### Akeneo - Fetch and convert - Family attributes into Alumio Base attributes
* This transformer will fetch the attributes data inside a family then converting them into Alumio Base attributes.

The step inside this transformer is as follow
1. It will called the transformer **"Akeneo - Fetch and update storage - Family Variants - Axes"** to determine super attribute that would translate to attribute is required in the CommerceTools.
2. It will transform the family structure into Alumio Base by calling the transformer **"Akeneo - Prepare convert - Labels - To localizations"** and **"Akeneo - Convert - Family to Alumio Base"**
3. After we convert the family we need to get the attribute data that attached to this family. We do it by:
   * **"Akeneo - Fetch - Attribute by code"** this transformer will fetch the attribute data from Akeneo.
   * **"Akeneo - Prepare convert - Labels - To localizations"** this transformer will prepare the labels in Alumio Base.
   * **"Akeneo  - Check and fetch - Attribute options"** 
      * This transformer will fetch the options from the attribute options when the attribute type is simple select or multiselect.
      * This transformer will fetch the options from the entity records when the attribute type is reference entity or reference entity 
   * **"Akeneo - Convert - Attribute - To Alumio Base Attribute"** this transformer will convert the attribute structure into Alumio Base.
   * **"Akeneo - Map - Type code - To Alumio Base code"** this transformer will convert the attribute code value into Alumio Base.
   * **"Akeneo - Check - Axes - Is Required"** This transformer checks the super attribute using storage Akeneo - Family Variants - Axes that created earlier at **"Akeneo - Fetch and update storage - Family Variants - Axes"**.

### Akeneo - Filter previous - Family
* This transformer will filter families from the previous iteration to avoid duplication.
