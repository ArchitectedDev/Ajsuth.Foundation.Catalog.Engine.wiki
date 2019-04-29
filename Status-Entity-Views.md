## Introduction
The Status entity views provides information about the state of the sellable item/variant used in determining whether it has been correctly configured.

### Site-Ready Status
The Site-Ready Status entity view is the overview for whether the sellable item or variant has been configured correctly to be able to be sold in the Storefront.

### Pricing Status
The Pricing Status entity view shows the expected List Pricing and Sell Pricing for each available currency of each Catalog. It also renders the messaging that can be used to track how a List Price or Sell Price was determined.

### Inventory Status
The Inventory Status entity view provides the calculated state of the inventory for each catalog's associated Inventory Set.

For Sellable Items, the inventory state will be determined by iterating over the variants to identify the first variant that has a valid inventory status (in stock, on pre-order, on back order, perpetual). This is to determine that there is at least one variant with valid inventory.

#### Inventory Statuses
* In Stock: The item has stock available to sell.
* On Pre-Order: The item has stock on pre-order that can be sold.
* On Back-Order: The item has stock on back order that can be sold.
* Perpetual: The item is available to sell. Stock levels are not considered.
* Out of Stock: The item is not available to sell as there is no stock, including pre-order and back-order stock.
* Not Available: The item is not available to sell. Normally due to no inventory being assigned to the item.

## Disabling This Feature
In the desired environment configuration file, add or update the **CatalogFeatureEnablementPolicy**, setting the **StatusViews** property to **false**.

```javascript
{
  "$type": "Ajsuth.Foundation.Catalog.Engine.Policies.CatalogFeatureEnablementPolicy, Ajsuth.Foundation.Catalog.Engine", 
  "StatusViews": false
}
```