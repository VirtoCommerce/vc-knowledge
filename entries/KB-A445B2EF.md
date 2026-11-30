---
id: KB-A445B2EF
subject: For an organization member, the /cart Select-address popup loads organization addresses sorted isFavorite:desc, so the first Address-header click sends name:asc on both pre-fix and fixed VcTable builds
plane: experiential
question: Why does the first click on the Address header of the cart Select-address popup give ascending for an organization member even on a build with the VCST-6606 inverted-sort defect?
questions:
  - text: Which GraphQL operation and initial sort does the cart address popup use for an organization member?
  - text: Is the organization-member cart address popup a valid path to reproduce VCST-6606?
  - text: What is the default sort of GetCurrentOrganizationAddresses in the cart Select address dialog?
status: active
appliesTo:
  - axis: component
    value: select-address-modal
  - axis: role
    value: organization member
  - axis: surface
    value: storefront-ui
anchors:
  - coordinate: /cart
  - coordinate: Query.currentOrganizationAddresses
evidence:
  - method: observation
    deployment: vcst_qa
    build: 56f07d69d90abb81
    conditions: theme=2.63.0 (RED) and 2.64.0-pr-2711-02eb-02eba220 (GREEN, API proxied to vcst_qa); store=B2B-store; role=organization member; browser=chromium
    at: 2026-11-30T11:06:17.511Z
    by: session:22709022
    who: Lenajava1
---
Signed in as a user who belongs to an organization (B2B-store, 2 org addresses), /cart > Shipping address change button opens Select address with 4 columns (Address sortable; Description, Country, Active not sortable). The popup's data comes from GetCurrentOrganizationAddresses fired at page load with sort isFavorite:desc; all th carry aria-sort=none. On pre-fix theme 2.63.0 the first click on Address gave aria-sort=ascending and sort name:asc, the second descending / name:desc: the defect inverts the CURRENT direction (desc -> asc), which coincides with the correct 'new column starts asc'. On theme 2.64.0-pr-2711 (fix) the same sequence holds (asc, desc, asc), and closing/reopening the popup in one page load keeps the last direction; next click toggles. So the organization-member popup cannot discriminate the VCST-6606 defect from its fix; only a popup whose initial sort is ascending (personal addresses) or a table whose default sort is desc on a different column can.
