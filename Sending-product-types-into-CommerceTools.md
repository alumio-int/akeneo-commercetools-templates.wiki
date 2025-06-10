# Description 

In Alumio, go to **"Integrations → Route → Synchronize CommerceTools Product Types - From Akeneo Families and Attributes"**
Then go to the outgoing **"CommerceTools - Send - Product types"**.

This Outgoing will transform the Alumio Base Families and attributes into CommerceTools product types and check to create or update product types with the data from this outgoing previous iteration.

There some transformer inside this outgoing to send:
1. Alumio Base - Convert Values - Family - Attributes - Options - Localization localeCode into CommerceTools localeCode.
2. CommerceTools - Convert - Product types from Alumio base Family.
3. CommerceTools - Check and send - Product type.

### Alumio Base - Convert Values - Family - Attributes - Options - Localization localeCode into CommerceTools localeCode
* Convert all localCode into CommerceTools inside the Alumio Base Family and Attributes.

### CommerceTools - Convert - Product types from Alumio base Family
* Convert all localCode into CommerceTools inside the Alumio Base Family and Attributes.
* It will call other transformer to convert the Attributes:
   * **"CommerceTools - Convert - Attributes from Alumio Base"** this transformer will convert Alumio base Attributes into CommerceTools Attributes.
   * It will call other transformer to convert the Attributes options if exists:
      *  **"CommerceTools - Convert - Lenum from Alumio Base"** Convert Alumio base option into lenum value

### CommerceTools - Check and send - Product type