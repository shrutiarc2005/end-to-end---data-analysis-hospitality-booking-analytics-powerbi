## Problem
Hotel bookings are being cancelled at a high rate, and a large share of the revenue booked is never realised. About one in four bookings is cancelled, and roughly 15% of generated revenue is lost. Occupancy is also low, at 58% overall.

## Solution
A Power BI report that shows where revenue is lost, which segments drive cancellations, and how much revenue could be recovered if cancellations fall. The model uses a star schema, with DAX measures for leakage, cancellation rates, occupancy and a what-if estimate.

## Insights
1. **Cancellations cause almost all the leakage.** Checked-out and no-show bookings realise 100% of their revenue. Cancelled bookings realise only 40%, and they account for about 0.30B of the 0.30B+ gap.
2. **Cancellations are consistent across segments.** The cancellation rate is about 25% for every platform, city, room class, hotel category and lead time. The problem is systemic, so a single channel or city fix won't solve it.
3. **Each cancellation is costly.** On average, each cancelled booking loses a significant share of its value, so reducing cancellations has a direct revenue effect.
4. **Occupancy is weakest at Atliq Seasons (44.5%).** Atliq Blu has the highest occupancy at 63%, so Atliq Seasons is the first hotel to investigate.
5. **Policy is the likely lever.** Because cancellations don't vary by segment, changes such as cancellation terms, deposits or refund rules are more promising than targeting one channel.

## Recommendations
- Review cancellation and refund policies, starting with the policies that apply to cancellations at the highest-value bookings.
- Test deposits or stricter terms on a pilot group, then measure the change in cancellation rate.
- Investigate Atliq Seasons' low occupancy: pricing, location, room mix or demand.
- Collect cancellation reasons and refund terms, so the next analysis can confirm the causes.

## Limitations
The data has no cancellation reasons, refund terms or guest-level information, so the causes of cancellation can't be confirmed from this analysis.
