---
id: KB-1A7A89AB
subject: Invoice PDF endpoint renders the order's STORE-scoped InvoiceEmailNotification, falling back to the global one
plane: experiential
question: Which InvoiceEmailNotification template does GET api/order/customerOrders/invoice/{orderNumber} render into the PDF?
questions:
  - text: Does the invoice PDF use the store-specific or the global invoice template?
  - text: How do I customize the invoice PDF for one store only?
  - text: Why does the invoice PDF ignore my edit of the global InvoiceEmailNotification template?
status: active
appliesTo:
  - axis: surface
    value: rest-api
anchors:
  - coordinate: GET /api/order/customerOrders/invoice/{id}
evidence:
  - method: source
    deployment: vc-module-order@69345b0
    at: 2026-12-18T11:20:22.774Z
    by: session:7d344df2
---
OrderModuleController.GetInvoicePdf loads the order by number, checks Read permission on the order, then calls notificationSearchService.GetNotificationAsync<InvoiceEmailNotification>(new TenantIdentity(order.StoreId, "Store")), sets the order and order.LanguageCode on it, renders the template into an email message and converts message.Body to PDF. So a store-scoped InvoiceEmailNotification template (Stores → store → Notification widget) wins over the global one for that store's orders; the global template applies when the store has none. A stored (customized) template takes priority over the predefined, module-shipped one and is rendered as stored. An empty rendered body throws "Document could not be rendered because InvoiceEmailNotification template is empty."
