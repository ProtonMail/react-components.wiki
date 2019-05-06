## Subsciption modal

The API is returning `Subscription.Plans` which give use the list of plan (+addons) the user is having. The UI let the user edit his subscription in different places: `PlansSection`, `BillingSection` and `SubscriptionSection`. All plan customization happens in `SubscriptionModal`. Since the API is expecting a `PlanIDs` Object (`{ planID: quantity }`), we decided to setup the model like that:

``` js
{
   planName: quantity
}
```

The function `mergePlansMap` builds this `plansMap` from the current subscription and the user demand. We do it case per case to make it easier to maintain.

### User demands
```
{} // unsubscribing
{ vpnplus: 1 }
{ plus: 1 }
{ vpnplus: 1, plus: 1 }
{ professional: 1 }
{ vpnplus: 1, professional: 1 }
{ visionary: 1 }
```

## Subscription sections

The function `formatPlans` helps to structure an Object to list plans and addons. It merges addons to add up `MaxAddresses`, `MaxSpace`, `MaxMembers`, `MaxVPN`, `MaxDomains`, `Amount` and `Quantity`.