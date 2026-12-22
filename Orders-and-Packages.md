# Orders and packages

Any task can track an order: what you bought, from whom, and the packages
it ships in. Status is set by hand; Geas links to each carrier's tracking
page rather than looking packages up.

## Adding an order

- **From the Orders view:** **Add an order** (or the **+** button once you
  have some). Fill in what's coming, the vendor, the order number and,
  if you have it, a tracking number. A vendor alone is enough: the task is
  called *Order from Tayda*. The task goes in the Inbox and opens.
- **On an existing task:** open it and choose **Track an order**.

<img src="images/new-order.png" alt="The New order dialog: what's coming, vendor, order number and tracking number" width="800">

## In the task sheet

- **Status:** Ordered, Shipped, Out for delivery, Delivered, Problem or
  Returned.
- **Vendor**, **Order number** and **Order page** (a link; the ↗ button
  opens it).
- **Packages:** paste a tracking number into **Paste a tracking number**
  and press Enter. The carrier is worked out from the number's shape:

  | Carrier | Looks like |
  |---|---|
  | UPS | `1Z` and 16 letters or digits |
  | USPS | 20–22 digits starting 91–95, or an international postal number: two letters, nine digits and a country code, like `EC123456789US` or `LA123456789CN` |
  | FedEx | 12 or 15 digits, or 22 starting 96 |
  | DHL | 10 digits, or `JJD…` |
  | GOFO | `YT` and 16 digits (YunExpress, which GOFO delivers in the US), or `GFUS…` and `CIUS…` |
  | Amazon | `TBA` and 12 digits (`TBC` in Canada, `TBM` in Mexico) |

  Mail from another country's post is handed to USPS when it arrives,
  so those numbers open on USPS. YunExpress `YT…` numbers are listed as
  GOFO but open on YunExpress's own tracking site, yuntrack.com. A number Geas doesn't recognize is
  kept as *Other*, with no tracking link.

  Adding the first package to an order at *Ordered* marks it *Shipped*.
  Each package has **Add ETA** (a date), a ↗ button for the carrier's
  tracking page, and × to remove it.
- **×** next to the status stops tracking the order.

When you set an open task's order to **Delivered**, Geas offers **Mark
done** to finish the task too.

<img src="images/order-sheet.png" alt="A task sheet tracking an order: status Shipped, vendor, order number, and a USPS package arriving today" width="800">

## The Orders view

**Orders** in the sidebar (with a count of open orders) groups tasks by
status: Ordered, Shipped, Out for delivery and Problem, then Delivered and
Returned collapsed. Each shows the vendor and order number, and each
package its carrier, tracking number, ETA and a tracking-page button.

<img src="images/orders.png" alt="The Orders view grouped into Ordered, Shipped and a collapsed Delivered" width="800">

## Elsewhere

- A task's row shows *Arrives Fri*, *2 in transit*, or the order's status.
- **Today** has a **Packages arriving** section for packages due today or
  late.

## In the terminal

`geas order`, `geas track` and `geas orders`; see
[Command line](Command-Line#orders-and-packages).
