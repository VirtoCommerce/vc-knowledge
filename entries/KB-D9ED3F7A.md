---
id: KB-D9ED3F7A
subject: A pickup location saved onto a cart whose shipment is still FixedRate stores the location id in customer preference CartShipmentLastAddress.FixedRate, after which every addOrUpdateCartShipment of that user fails with JSON_READER and /cart never finishes loading
plane: experiential
question: Why does Mutation.addOrUpdateCartShipment fail with errors[] code JSON_READER and /cart hang on a spinner?
questions:
  - text: What does JSON_READER on addOrUpdateCartShipment mean?
  - text: Why is /cart stuck loading after choosing a pickup point?
  - text: What is in CartShipmentLastAddress.FixedRate when cart shipment saves fail?
status: active
appliesTo:
  - axis: feature
    value: bopis
  - axis: surface
    value: xapi
anchors:
  - coordinate: Mutation.addOrUpdateCartShipment
  - coordinate: POST /api/customer-preferences/search
  - coordinate: /cart
evidence:
  - method: observation
    deployment: vcptcore_qa1
    build: 18395f69047b73f5
    conditions: theme=2.64.0-pr-2741-7d21-7d2118f1; role=personal customer; store=B2B-store
    defect: suspected
    at: 2026-12-07T21:17:47.725Z
    by: session:8700d066
---
Signed-in personal customer, B2B-store. After adding a product on /cart and clicking Pickup, choosing a location sent AddOrUpdateCartShipment {shipment:{id, pickupLocationId}} without shipmentMethodCode while the server shipment was still FixedRate. It returned HTTP 200 with errors[].extensions.code JSON_READER ('Error trying to resolve field addOrUpdateCartShipment'). POST /api/customer-preferences/search then showed CartShipmentLastAddress.FixedRate = the 36-char pickup location id (the FixedRate key normally holds an address JSON). From then on the /cart page's automatic AddOrUpdateCartShipment {shipment:{}} failed with JSON_READER on every load and the cart main area stayed on a spinner. Deleting that preference (DELETE /api/customer-preferences?ids=) restored /cart at once. On a second attempt the Pickup toggle first sent BuyOnlinePickupInStore/Pickup and the selection worked, so the trigger (shipment still FixedRate when the location is picked) was not reproduced on demand.
