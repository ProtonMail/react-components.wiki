## Subsciption modal

The API is returning `Subscription.Plans` which give use the list of plan (+addons) the user is having. The UI let the user edit his subscription in different places: `PlansSection`, `BillingSection` and `SubscriptionSection`. All plan customization happens in `SubscriptionModal`. Since the API is expecting a `PlanIDs` Object (`{ planID: quantity }`), we decided to setup the model like that: `{ planName: quantity }`

### plansMap

``` json
{
   "plus": 1,
   "5address": 4,
   "1gb": 4,
   "1member": 3, 
   "vpnplus": 1,
   "1vpn": 7
}
```

⚠️ some plan name starts with a `Number`.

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