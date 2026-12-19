# Forward Deployers

[Forward Deployers](https://forwarddeployers.com/) helps software vendors and CRM implementation partners get customer data ready for go-live. A [deployment diagnostic](https://forwarddeployers.com/saas-implementation-services/) focuses on one stalled or at-risk launch.

## Can we import the same file twice?

Try the [worked import preview](https://forwarddeployers.com/examples/customer-data-onboarding/) with the [four fictional assets](source.csv). Compare your proposed actions with the [review register](review.csv).

| Check | First import | Replay after the two creates succeed |
| --- | ---: | ---: |
| Create | 2 | 0 |
| Hold | 2 | 2 |
| Unchanged | 0 | 2 |
| Update | 0 | 0 |

1. Identify each record by its external asset ID. A location label can describe more than one place.
2. Ask the customer’s facilities lead to resolve “NC” for asset A-0041. The fictional asset register confirms North Campus for this asset only. Keep the retired and missing locations on hold.
3. Check the approved locations in the target, then replay the same file. Stop if the second preview proposes another create or silently changes a previously accepted value.

A real review needs an owner for each hold, evidence for each decision and someone responsible for verifying the result after release. Use the [field guide to forward deployment](https://forwarddeployers.com/forward-deployment/) to plan that handoff. Keep customer exports and credentials out of this public repository.
