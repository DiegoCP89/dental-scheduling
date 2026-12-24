# ADR-003: WhatsApp connection method

- **Status:** Accepted
- **Date:** 2026-12-24

## Context and problem

The assistant talks to patients through WhatsApp. The planned gateway,
Evolution API, can connect through Baileys (unofficial) or through the
official WhatsApp Cloud API. The choice affects compliance, patient data,
reliability and maintenance.

## Decision drivers

Knockout criteria (an option that fails is discarded):

1. Compliance with the WhatsApp terms
2. LGPD: control over where patient data is processed
3. The clinic can keep its current number or use a new one

Trade-off criteria, in order:

1. Reliability
2. Setup effort per clinic
3. Cost

## Considered options

1. Evolution API with Baileys
2. Evolution API with the WhatsApp Cloud API
3. WhatsApp Cloud API directly

## Pros and cons

| Option                   | Pros                                                | Cons                                                                                  |
| ------------------------ | --------------------------------------------------- | ------------------------------------------------------------------------------------- |
| 1. Evolution + Baileys   | No Meta onboarding; no fee per message              | Fails criterion 1: unofficial clients violate the terms and can get the number banned |
| 2. Evolution + Cloud API | Official channel; ready-made integrations           | Extra service and database to run; license activation from v2.4.0; more data exposure |
| 3. Cloud API directly    | Official channel; fewest dependencies; full control | We must build webhook handling, retries and an inbox if one is needed                 |

## Decision outcome

Chosen option: **3. WhatsApp Cloud API directly**. It meets the knockout
criteria with the fewest parts to operate, secure and monitor.

- All WhatsApp code stays in one module, so the rest of the system does not
  depend on Meta's API.
- The webhook validates Meta's signature and ignores duplicate events.
- Numbers are registered with local storage in Brazil (`BR`).
- The pilot uses a new number. The clinic keeps its current number for
  regular service.
- If the assistant fails, the system alerts the clinic through a channel
  that does not depend on WhatsApp, and staff contact the patient.

### Consequences

- Positive: lower ban risk, fewer places that hold patient data, and no
  gateway to maintain.
- Negative: more code to write and test, dependence on Meta's prices and
  rules, and no shared inbox during the pilot.

### LGPD impact

With local storage, message content is stored at rest in Brazil. It may still
be processed abroad for up to 60 minutes, and the contact book stays in Meta
data centers regardless of this setting. The privacy notice must cover this.
Legal review is still required.

## Open points

- Whether coexistence (same number in the app and the API) works in Brazil.
- Whether serving several clinics requires becoming a Meta Tech Provider,
  which needs business verification and App Review.
- Meta restricts AI providers whose main product is the AI itself. We
  understand that a booking assistant is outside this rule, but Meta decides.

## Revisit when

- Meta changes its prices, AI rules or onboarding requirements.
- Clinics need a shared inbox or channels other than WhatsApp.
- Onboarding a clinic takes too long to be viable.

## References

Checked on 2026-12-24.

- [About unofficial WhatsApp apps](https://faq.whatsapp.com/1217634902127718)
- [Business phone numbers](https://developers.facebook.com/documentation/business-messaging/whatsapp/business-phone-numbers/phone-numbers)
- [Coexistence](https://developers.facebook.com/documentation/business-messaging/whatsapp/embedded-signup/onboarding-business-app-users)
- [Local storage](https://developers.facebook.com/documentation/business-messaging/whatsapp/local-storage)
- [Webhooks](https://developers.facebook.com/documentation/business-messaging/whatsapp/webhooks/create-webhook-endpoint)
- [Pricing](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing)
- [Tech Providers](https://developers.facebook.com/documentation/business-messaging/whatsapp/solution-providers/get-started-for-tech-providers)
- [Platform terms](https://www.facebook.com/legal/Meta-Terms-for-WhatsApp-Business-Platform)
- [Evolution API](https://github.com/evolution-foundation/evolution-api)
