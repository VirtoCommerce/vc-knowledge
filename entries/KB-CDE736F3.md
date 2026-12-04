---
id: KB-CDE736F3
subject: DELETE /api/order/customerOrders?ids= deletes every order the caller may delete and answers 403 if any id was not allowed, so a 403 can follow a partial delete
plane: experiential
question: With order:delete limited to OnlyOrderResponsibleScope, what does DELETE /api/order/customerOrders?ids= do with a mix of the caller's own orders, other employees' orders and unknown ids?
questions:
  - text: Is a bulk order delete all-or-nothing when one order is not the caller's?
  - text: Why did my own order disappear although the delete call returned 403?
  - text: What does the order delete API return for a non-existent order id?
status: active
appliesTo:
  - axis: area
    value: orders
  - axis: role
    value: back-office manager with order:delete onlyorderresponsiblescope
  - axis: surface
    value: rest-api
anchors:
  - coordinate: DELETE /api/order/customerOrders
evidence:
  - method: observation
    deployment: vcptcore_qa
    build: d7bc034d62d359f6
    conditions: module:VirtoCommerce.Orders=3.1025.0-pr-516-4640; platform=3.1106.0; role=order:delete OnlyOrderResponsibleScope
    at: 2026-12-04T12:23:49.464Z
    by: session:e9846b85
    who: kutasinaelena
---
On vcptcore (Orders 3.1025.0-pr-516-4640, platform 3.1106.0), a Manager whose role grants order:delete with OnlyOrderResponsibleScope was given order O1 (employeeId = the caller's user id) and O2 (employeeId = admin). Results as that user: ids=O2 gives 403 and O2 is kept. A non-existent id gives 204. ids=O2&ids=<unknown> gives 403 and nothing is deleted. ids=O1&ids=O2 gives 403, yet O1 IS deleted (GET 404) and O2 is kept. I ran it again with fresh orders and the other order first in the query (ids=B&ids=A); the result was the same: 403, and A was deleted. The source agrees: OrderModuleController.DeleteOrdersByIds loops over the ids, skips the ones it cannot find, deletes each order that passes authorization, and returns Forbid() at the end if any order failed. A 403 from this endpoint therefore does not mean nothing was deleted. Re-read the orders after a mixed bulk delete.
