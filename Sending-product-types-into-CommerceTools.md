# Description 

In Alumio, go to **"Integrations → Route → Synchronize CommerceTools Product Types - From Akeneo Families and Attributes"**
Then go to the outgoing **"CommerceTools - Send - Product types"**.

This Outgoing will transform the Alumio Base Families and attributes into CommerceTools product types and check to create or update product types with the data from this outgoing previous iteration.

There some transformer inside this outgoing to send:
1. Alumio Base - Convert Values - Family - Attributes - Options - Localization localeCode into CommerceTools localeCode.
2. CommerceTools - Convert - Product types from Alumio base Family.
3. CommerceTools - Check and send - Product type.

### Alumio Base - Convert Values - Family - Attributes - Options - Localization localeCode into CommerceTools localeCode
* Convert all localCode into CommerceTools inside the Alumio Base Family and Attributes (including common attributes and variant attributes if exists).

### CommerceTools - Convert - Product types from Alumio base Family
* Convert all localCode into CommerceTools inside the Alumio Base Family and Attributes.
* It will call other transformer to convert the Attributes:
   * **"CommerceTools - Convert - Attributes from Alumio Base"** this transformer will convert Alumio base Attributes into CommerceTools Attributes.
   * It will call other transformer to convert the Attributes options if exists:
      *  **"CommerceTools - Convert - Lenum from Alumio Base"** Convert Alumio base option into lenum value
   * Note : for now all file and image attributes are outside this template scope so they won't be synced
   * It will also call **"CommerceTools - Convert - Product types attributes from Common Attributes and Variant Attributes"** if there any common attributes and variant attributes to convert them into payload
   * A simple product that a family doesn't have a variant in Akeneo should only have product level attributes, but this concept doesn't work well in CommerceTools. To accommodate this issue, we provide a solution to customize this into a variant attribute by changing the list that has the value add_attribute_to_become_variant_here. You can build the list here to make it possible to send simple products without family variants into CommerceTools.

<img width="1135" height="499" alt="image" src="https://github.com/user-attachments/assets/c5d7d64b-5975-4f72-96ca-064560b0baea" />

### CommerceTools - Check and send - Product type
* Check and send they payload for Product Type.
* It will call other transformer for update process:
  * **"CommerceTools - Prepare Update - Product type - Check name"** this transformer will check the product type for name change and add to actions.
  * **"CommerceTools - Prepare Update - Product type - Check description"** this transformer will check the product type for description change and add to actions.
  * **"CommerceTools - Prepare Update - Product type - Check attributes"** this transformer will check all the attributes for any change and add them into actions. It will call several transformer to achieve this. Because the complexicity of how this work, please contact Alumio if you need any modification.
  * We found issue about the update process being timeout, this will be enhance in later version


