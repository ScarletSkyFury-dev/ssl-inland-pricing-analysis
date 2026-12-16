# Methodology and maintenance rules

All numerical examples are [synthetic scenarios](../data/README.md). They
preserve analytical mechanics, not actual quotes, demand or business results.

## Routing and field mapping

A generic input may map `Destino Nome` to the ocean gateway, `Destino Delivery
Nome` to delivery and populated `Destino Final Nome` to the inland ramp. A
quote's first POD is not necessarily its final ramp. Keep distinct ramp options
separate. If the ramp or equivalent Rail-only quote is unknown, mark the local
truck amount pending instead of inventing it.

## Direct truck and combined rail quotes

Sum applicable haulage/on-carriage/landfreight, fuel, emergency fuel, inland fuel
and chassis on a consistent equipment/service basis.

`Isolated Truck Drayage = Combined Rail+Door Total - Rail Ramp Only Total`

Both totals need comparable components. Chassis charged on both sides cancels;
a missing/differently scoped component needs review. Preserve component detail
in dated records, including source evidence for any approved public observations.

### MSC direct from the port

Calculate the per-equipment inland rate by adding the three MSC quote lines
below. Record their amounts and currency with the quote.

- `ONCARRIAGE`
- `FUEL ESCALATION SURCHARGE`
- `Chassis usage charge [CUC]`, which may be listed under Import Surcharges

`MSC direct inland rate = ONCARRIAGE + FUEL ESCALATION SURCHARGE + Chassis usage charge (CUC)`

Use only these three lines from the MSC quote. The shipment total may include
ocean freight, wharfage, port security and other charges. Apply this rule to
direct port-to-door service.

### MSC delivery via a rail ramp

Quote the door delivery and the corresponding ramp-only service on comparable
rail routing, equipment, currency and validity.

Subtract the ramp-only `ONCARRIAGE` and `FUEL ESCALATION SURCHARGE` from the
same two lines on the rail-plus-door quote. For a trucking benchmark that
includes chassis, add the applicable delivery `Chassis usage charge [CUC]`
once. If the same chassis charge appears on both quotes, subtracting the
two chassis-inclusive totals gives the difference before chassis.

Record the scope used and the component amounts from both quotes. Use the
same chassis basis for carrier averages and historical comparisons.

### Hapag-Lloyd direct from the port

For direct port-to-door service, use the quoted equipment column and sum these
four destination charges in the same currency. Record each amount with the
equipment type and validity period.

- Destination Landfreight Truck
- Fuel Destination Inland Truck
- Chassis Usage Destination
- Emergency Fuel Destination Truck

### Hapag-Lloyd delivery via a rail ramp

Quote door delivery on Combined Rail and quote Rail service to the ramp shown
on the door quote. Use comparable rail routing, equipment, currency and
validity for both quotes.

1. On the Combined Rail quote, sum Destination Landfreight, Emergency Fuel
   Destination, Chassis Usage Destination and Fuel Destination Inland.
2. On the ramp-only Rail quote, sum Destination Landfreight, Emergency Fuel
   Destination and Fuel Destination Inland. Include a chassis charge if the
   ramp-only quote explicitly applies one.
3. Subtract the ramp-only subtotal from the Combined Rail subtotal. Record both
   subtotals and the difference as the calculated trucking portion.

### Maersk truck quotes from a port or rail ramp

For a Maersk Truck quote, add the Haulage price and the Import Intermodal Fuel
Fee for the quoted equipment and departure date. Compare the sum with the
displayed Total price.

When the quote starts at the inland ramp and ends at the delivery point, use
the displayed truck total as the ramp-to-door rate.

Record any inclusions in the rate notes. Chassis and waiting time listed as
included are already covered by the quoted total.

## Commercial package normalization

Keep the commercial quote and service basis separate from its indicative
two-day-chassis equivalent. Bundled price differences need not equal standalone
accessorial arithmetic. An analytical estimate is not a supplier quote.

The demo standard All-in package means two chassis days, prepull and one storage
day, with a hypothetical USD 120-200 adjustment. The enhanced package adds one
chassis day and one storage day; fictional reference assumptions of USD 45 and
USD 50 produce a USD 215-295 adjustment. These are teaching assumptions, not
price guidance or a lane's actual policy.

`Equivalent range = package quote - maximum adjustment through package quote - minimum adjustment`

CSV point equivalents use the range midpoint; the report shows both bounds.
Direct two-day demo quotes require no adjustment. Real packages require
independently supported inputs rather than this hypothetical adjustment.

## Averages, winners and modeled differences

`SSL average = sum(valid comparable numeric prices) / count(valid comparable numeric prices)`

Exclude No Service, No Pricing, Pending and routing-incomparable prices. No
valid price means an undefined average; one valid price is its own average.
Report the number of carrier prices used in each lane and route average.
The SSL winner is the lowest comparable available SSL, not the entire market.

`Modeled difference = (SSL average - commercial comparator) * demo container volume`

`Destination average = sum(route average * route volume) / sum(route volume)`

Negative differences mean a more expensive commercial scenario. Positive
modeled differences are not realized savings or evidence of competitiveness.
Aggregate unrounded values, then round USD to cents; sums of rounded rows may
differ by a cent. Demo volume rankings are not actual demand. Normalize package
ranges before like-for-like comparisons.

## Quarterly rate comparisons

Capture a dated SSL rate snapshot at least once per calendar quarter. Refresh
sooner when changes to validity, fuel or surcharges warrant it. Keep previous
snapshots and retain the quote status, equipment, gateway or ramp, service
scope, currency, and validity for each carrier and lane.

Compare each snapshot with the immediately preceding dated snapshot for the
same lane and routing. For each carrier with comparable numeric prices in both
snapshots, calculate the dollar change as current minus previous. Calculate
the percentage change as `(current - previous) / previous * 100` when the
previous price is positive. Show changes in quote availability separately and
leave the price change blank when either snapshot lacks a comparable price.

Show each snapshot's SSL average, contributing carrier names and count, and
the change between the two averages. If carrier coverage differs, also show
the change between averages calculated from the carriers with comparable
prices in both snapshots. This measures price movement within the same set of
carriers. Leave the same-carrier change blank if the two sets have no
priced carrier in common.

Use a comparison table with the lane and routing, carrier or average, prior
and current quote dates and rates, dollar change, percentage change, and
availability or carrier coverage.

## Status and historical structure

- Available: numeric scenario price.
- No Service: scenario service unavailable.
- No Pricing: no usable scenario price.
- Pending: routing/quote evidence needed.
- Excluded - different routing: cannot enter a same-basis average.

Retain prior observations and snapshots when adding a dated scenario. The two
generator dates are fictional. For approved actual public series, record exact
publication/quote dates, validity, provenance and comparable components. Refresh
when validity or fuel/surcharge changes require it; demos are never usable quotes.
