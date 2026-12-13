# Payment-channel refund playbook

Official guidance checked 2026-12-12. Recheck policies and deadlines before use. Identify the actual merchant from the receipt, not the device or login method. Apple Pay/Google Pay wallets are not the same as App Store/Google Play purchases. Cancel unwanted renewals separately; cancellation is not a refund.

| Purchase channel | First route | If unsuccessful |
|---|---|---|
| Apple App Store | Apple refund portal | Reconsideration plus human Apple Support billing adviser, senior adviser if needed; applicable consumer remedies |
| Google Play | Google refund request promptly; developer review | Human Google Play Support and manual reconsideration; supervisor and Anthropic developer review in parallel |
| Claude website, direct card payment | Brief merchant refund attempt; prioritize eligible chargeback as first external recovery route | Formal bank complaint and ombudsman; human/executive escalation, mediation or media |
| Other or unclear | Identify actual seller and its refund procedure | Appropriate issuer or consumer remedies |

## Apple App Store

- Refund portal: https://reportaproblem.apple.com/
- Official instructions: https://support.apple.com/en-us/118223
- Apple Support: https://getsupport.apple.com/

Sign in with the purchasing Apple Account, select Request a refund, select the truthful reason and Claude subscription, and submit. Apple generally provides an update within 24–48 hours, not necessarily approval or funds credited. If the first refund request is denied, actively request reconsideration in the portal if offered and contact Apple Support at https://getsupport.apple.com/ via available human chat or phone. Ask a billing adviser to manually review the refusal with the receipt, previous decision and evidence of lost paid access. If unresolved, ask for a senior adviser or billing escalation. Even when the portal has no further review option, ask human support what alternatives remain. Human intervention may help but does not guarantee reversal. Anthropic's official refund guide says it cannot refund App Store charges. Cancel future renewals separately. Account reinstatement and data access remain separate Anthropic issues.

## Google Play

- Refund procedure: https://support.google.com/googleplay/answer/15574897
- Refund policies: https://support.google.com/googleplay/answer/2479637
- Order history: https://play.google.com/store/account/orderhistory
- Google Play human support: https://support.google.com/googleplay/gethelp (contact options vary by country/account)
- Developer support: https://support.claude.com/en/articles/9015913-how-to-get-support

Use Google's refund form promptly or select Report a problem for the order in the purchasing Google Account's order history. Google generally directs requests after 48 hours to the developer; this is not an automatic approval rule or universal legal deadline. Google says decisions usually take one day, sometimes up to four. Anthropic's official guide directs Android subscribers to its support team for eligibility review; for inactive subscriptions provide the Google Play account email or GPA order number. If the first Google refund request is denied, seek a human Google Play support agent through Get Help, request manual reconsideration with the GPA order number, prior denial and supporting evidence, and ask for a supervisor or billing specialist if necessary. Pursue Anthropic's developer-side refund review in parallel, including focused executive CC on unresolved correspondence. Google may direct further refund requests to the developer rather than provide another review. Preserve the decisions and cancel unwanted renewals separately. Check local consumer rights and eligible payment remedies if unresolved.

## Urgent Google Play route: KYC requested immediately after subscription

KYC (Know Your Customer) here means an identity-verification requirement. If Claude requests identity verification immediately after a paid Google Play purchase and the user cannot complete it or prefers a refund rather than proceeding, prioritize the Google Play refund request immediately. Ask when the payment was made and whether access is blocked. Do not wait for Anthropic support or for the verification outcome to pass the first 48 hours.

**Target: submit within 48 hours of the actual purchase time, preferably the same day.** Google’s official guidance generally directs users to the developer after 48 hours. This is a critical practical window for the store route, not a guarantee of approval or an absolute cutoff for all refunds and legal rights. Regional policies can differ, including in the EEA and UK. Source: https://support.google.com/googleplay/answer/15574897 (checked 2026-12-13).

1. Open Google Play using the purchasing account. Under Payments & subscriptions > Subscriptions, cancel unwanted renewal if appropriate; cancellation alone does not request a refund.
2. Use the official refund request https://support.google.com/googleplay/answer/15574897 or open https://play.google.com/store/account/orderhistory > find the Claude transaction > Report a problem > request a refund. Mobile menu labels and refund options can vary.
3. State the actual verification issue concisely. Offer an English reason, adapted to the user's facts: "I purchased a Claude subscription, but immediately afterward I was asked to complete identity verification (KYC). I am unable to complete the verification and would like a refund." If the user simply chooses not to proceed, say so truthfully instead of claiming inability. Mention unavailable paid access only if true.
4. Preserve the receipt, order number, verification prompt (redacted), and submission timestamp. If refused, seek human Google Play support and Anthropic developer review in parallel. After 48 hours, prioritize the developer route as well; do not tell the user all remedies are lost.

Never suggest fabricated identity details, bypassing verification, or claiming an unauthorized transaction when the purchase was authorized. Do not publish identity documents or the user's private case. The practical tip is not an independently verified successful case.

## After the first app-store denial

Do not treat an automated rejection as the final opportunity. Use human support and available reconsideration channels; provide new or clarified evidence rather than identical repeated submissions. Research public user reports of successful store refunds and reversals; distinguish approval, actual funds received and whether human intervention was documented. Do not promise that support has override authority. See `message-templates.md` for Apple and Google human-review messages.

## Direct website card purchases: chargeback priority

Contact Anthropic promptly to request a refund and document the attempt. If the merchant refuses or fails to resolve the issue after reasonable efforts, make an eligible bank chargeback the first external recovery route. Do not require the user to wait weeks for an appeal, executive response, mediation or media. Ask the issuing bank about deadlines immediately, even while merchant correspondence continues. Preserve time-sensitive rights in parallel.

1. Identify the issuer, credit/debit/prepaid card, network, purchase amount and date, billing period, and actual service interruption date. Both credit and debit cards may qualify; prepaid cards depend on product rules. The same routing applies to traditional banks, credit unions, fintechs, and direct card issuers. Identify the network and actual issuer independently. For a non-card payment, verify the payment provider’s separate dispute mechanism instead of assuming a card chargeback exists.
2. Use the issuer's transaction dispute form, app, secure message or phone. Ask whether it can initiate a chargeback, which dispute condition applies, what deadline applies, and what evidence is required. Visa/Mastercard are networks; normally the issuer files the dispute.
3. For a prepaid service that was withdrawn, explain the unused service and outstanding amount. Visa condition 13.1 (Merchandise/Services Not Received) is a possible category to ask about, not an automatic entitlement. If a promised refund was not processed, ask about the relevant credit-not-processed category instead where appropriate. A contractual termination or merchant defense may affect eligibility. Never describe an authorized payment as fraud or unauthorized merely because access was later withdrawn.
4. Submit the receipt, redacted statement, subscription dates, restriction and cancellation notice, appeal result, refund request/denial, and any later merchant admission of error. Disclose material facts accurately, including relevant billing discrepancies. Calculate the supported outstanding amount using actual dates and terms; label estimates. Do not claim the used portion without a valid basis.
5. Get a case reference and confirm whether a network dispute was actually filed, rather than just reviewed internally. Verify deadlines with the issuer; Visa UK guidance mentions a usual 120-day period, but the applicable deadline and start date vary. Check separate statutory credit-card protections only where applicable.
6. If refused, ask for written reasons and the applicable rule. Use the formal bank complaint and competent financial ombudsman if available, based on the actual regulated entity and final response. Do not retry an exhausted chargeback without a new material reason or valid review procedure; instead consider targeted Anthropic human escalation, consumer mediation and media.

Official sources:
- Visa consumer guidance: https://www.visa.com/en-gb/personal/security/chargeback-purchase-disputes
- Claude refund guide: https://support.claude.com/en/articles/12386328-request-a-refund-for-a-paid-claude-plan
- Claude support: https://support.claude.com/en/articles/9015913-how-to-get-support

## Coordinate bank disputes and merchant refunds

Anthropic's refund guide states that its support team cannot issue refunds while payment disputes are pending. Confirm actual dispute status: an issuer inquiry or a bank declining to initiate a chargeback is not necessarily an active dispute. Do not tell users to withdraw an active dispute merely to get a review or on a vague refund promise. Check withdrawal/reopening consequences with the bank and obtain written merchant refund terms before the user decides. If any credit is issued, update the merchant, issuer and any ombudsman; never seek duplicate reimbursement. Distinguish provisional dispute credit from final credit, and a refund promise from cleared funds. A bank-handling compensation complaint may be separate.


**Mandatory next step after issuer refusal:** read `financial-complaints.md` for formal complaints, regulated-entity routing, financial ombudsman contacts, deadlines and compensation. Start `privacy-complaints.md` in parallel only if there is a genuine privacy issue.
