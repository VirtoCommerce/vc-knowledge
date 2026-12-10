---
id: KB-5F6C0FB9
subject: With the storefront in fr or de, the Datatrans sandbox lightbox renders its own labels in that language, but its footer 'Secure payment by Datatrans' and the embedded PayPal button ('Debit or Credit Card', 'Pay Later') stay English.
plane: experiential
question: Is every label in the Datatrans lightbox translated when the storefront locale is French or German?
questions:
  - text: Does the Datatrans payment window follow the storefront language?
  - text: Which strings stay English in the Datatrans lightbox under fr/de?
status: active
appliesTo:
  - axis: environment
    value: sandbox
  - axis: locale
    value: fr,de
  - axis: payment
    value: datatrans
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /account/orders/{id}/payment
  - coordinate: /checkout/payment
evidence:
  - method: observation
    deployment: vcst_qa
    build: c6fc24ac381443b5
    at: 2026-12-10T00:10:45.861Z
    by: session:94834e38
---
On /fr/account/orders/{id}/payment the storefront shows 'Paiement sécurisé' and 'Payer maintenant · $251.99'; the lightbox shows 'Veuillez choisir votre moyen de paiement', 'fermer', 'No de carte (Mastercard)', 'Date d'échéance', 'Payer USD 251.99'. On /de/... the storefront shows 'Sichere Zahlung' and 'Jetzt bezahlen · $251.99'; the lightbox shows 'Zahlungsart auswählen', 'Schliessen', 'Kartennummer (Mastercard)', 'Verfallsdatum', 'Zahlen USD 251.99'. In both locales the lightbox footer paragraph reads 'Secure payment by Datatrans' and the PayPal SDK button inside it reads 'Debit or Credit Card' / 'Pay Later' in English. These strings come from the Datatrans-hosted page and the PayPal SDK, not from the storefront, which passes the language correctly.
