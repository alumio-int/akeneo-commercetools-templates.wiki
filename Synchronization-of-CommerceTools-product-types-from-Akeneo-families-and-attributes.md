# Description

This section will explain how to properly sync all families and attributes from Akeneo into CommerceTools product types.
The step to do this is by
1. [Fetching families and attributes from Akeneo](https://github.com/alumio-int/akeneo-commercetools-templates/wiki/Fetching-families-and-attributes-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Families and Attributes"**.
2. [Fetching product types from CommerceTools](https://github.com/alumio-int/akeneo-commercetools-templates/wiki/Fetching-product-types-from-CommerceTools) by running the Incoming **"Commercetools - Fetch - Product types & Attributes"**.
3. [Sending product types into CommerceTools](https://github.com/alumio-int/akeneo-commercetools-templates/wiki/Sending-product-types-into-CommerceTools) by running the Route **"Synchronize CommerceTools Product Types - From Akeneo Families and Attributes"** and the Outgoing **"CommerceTools - Send - Product types"**.

You can make this at once using scheduler in [Automatic product types synchronization setup](https://github.com/alumio-int/akeneo-commercetools-templates/wiki/Automatic-product-types-synchronization-setup).