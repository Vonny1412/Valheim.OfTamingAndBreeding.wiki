
## Configuration Highlights

Common procreation parameters:  

- `Partner[]` – weighted list of possible partners
- `PartnerRecheckSeconds` – mourning timeout before partner is forgotten
- `Offspring[]` – weighted offspring pool
- `NeedPartner` / `NeedPartnerPrefab` – make offspring depend on a specific partner
- `ExtraSiblingChance` / `MaxSiblingsPerPregnancy` – sibling chain behavior

---

## Overview: One Procreation Cycle

A procreation cycle in OTAB consists of three phases:  

1. **Partner-type selection & binding** (optional)
2. **Offspring selection** (may depend on the partner)
3. **Pregnancy → Birth** (optionally with sibling chains)

The selected partner and offspring are kept stable until the cycle ends.  

---

## How the Logic Works (Simplified)

```text
On each procreation update (server-side):

1) If no partner is bound:
   - Try to select a valid partner type (if required)
   - If a partner type was found: bind partner type and reset offspring

2) If no offspring is selected:
   - Select an offspring (optionally partner-dependent)
   - Store whether a partner is required for this offspring
   - Roll offspring level upgrades (optional)

3) If offspring requires no partner:
   - Force partner = self (self-breeding mode)

4) If pregnant and due:
   - Spawn offspring
   - If sibling chain continues: instantly start next birth
   - Otherwise: end cycle (reset partner + offspring)

5) If not pregnant:
   - Check conditions (hungry, alerted, max creatures, partners nearby)
   - Increase love points
   - If love points reached: become pregnant
```

---

## Multiple Offspring (Sibling Chains)

OTAB can chain multiple births from a single pregnancy.  

After a birth occurs:  

- OTAB rolls `ExtraSiblingChance`
- If the roll succeeds and the maximum is not reached, the pregnancy is continued
- Otherwise, the procreation cycle ends and a new cycle starts (new partner and new offspring selection)

`MaxSiblingsPerPregnancy` controls the limit:  

- `0` means: no siblings (always one birth)
- `> 0` means: limited amount of chained siblings
- `-1` means: unlimited

---

## Partner-Type Binding

OTAB introduces an explicit partner-type binding phase before reproduction.  

Instead of treating all nearby creatures as interchangeable breeding partners,  
a creature binds the partner prefab type for the current procreation cycle.  

This bond exists for the duration of the current procreation cycle and serves  
as a stable reference for all following decisions.  

> This is not a permanent marriage, nor a bond to one specific creature instance; it is a technical lock to one partner type for a single reproduction cycle.

---

## Mourning & Partner Loss

When no valid creature of the bound partner type is available, OTAB does not immediately switch  
to another partner.  

Instead, a configurable mourning period is used before the bond is broken.  

This serves two important purposes:  

* It prevents rapid partner switching in crowded environments
* It allows strict separation between different partner-specific procreation outcomes

Because offspring selection can depend on the current partner,  
mixing partners within a single procreation cycle would lead to unstable  
or unintuitive results.  

Note: The mourning timeout is controlled per creature via `PartnerRecheckSeconds`.  
The global setting `MourningResetsLovePoints` only controls what happens when the mourning period actually expires.  

---

## No-Partner / Self-Breeding Stability

OTAB also supports reproduction without a partner.  

The partner-type binding system ensures that during such a no-partner procreation cycle:  

* No alternative partner search is performed
* The selected offspring remains stable for the entire cycle
* No unintended partner-based offspring switching occurs

Without explicit partner-type binding, self-breeding behavior would be prone to  
instability in environments where potential partners exist nearby.  

---

## Design Notes

### Why Partner-type binding is per cycle

OTAB intentionally binds a partner only for the duration of a single procreation cycle.  

This design freezes all partner-dependent decisions into a stable snapshot:  

* Partner selection
* Offspring selection
* Offspring requirements
* Sibling chains

Allowing partners to change mid-cycle would require constant re-evaluation of  
offspring validity, partner requirements and sibling consistency, resulting in  
complex, fragile and hard-to-debug behavior.  

### Stability Over Maximum Throughput

Partner-Type binding and mourning introduce a small reduction in total reproduction  
throughput compared to unrestricted partner switching.  

This tradeoff is intentional.  

In exchange, OTAB guarantees:  

* Stable and predictable offspring outcomes
* Clear separation between different partner-specific offspring pools
* Robust self-breeding behavior
* Deterministic sibling chains

The system favors **consistency and explainability** over maximizing birth frequency.  

### Why Mourning Exists

The mourning phase prevents rapid partner oscillation in crowded environments.  

Without it, creatures would constantly switch between nearby partners,  
leading to unstable bonding, unpredictable offspring selection and chaotic  
love point progression.  

Mourning ensures that partner loss is handled as a deliberate state transition,  
not as a frame-by-frame reaction.  
