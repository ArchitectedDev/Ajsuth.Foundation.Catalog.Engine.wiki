## Disabling This Feature
In the desired environment configuration file, add or update the **CatalogFeatureEnablementPolicy**, setting the **MoveImageActions** property to **false**.

```javascript
{
  "$type": "Ajsuth.Foundation.Catalog.Engine.Policies.CatalogFeatureEnablementPolicy, Ajsuth.Foundation.Catalog.Engine", 
  "MoveImageActions": false
}
```