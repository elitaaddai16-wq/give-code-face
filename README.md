# Give Code a Face
**Name:** Elita Maame Ama Addai 

**Cohort:** Cohort A

**Brief chosen:** Mobile Money Fee Calculator

## Live app
https://ghana-mobile-fee-compass.lovable.app

## How to run main.py

1. Install Python 3 (python.org).
2. Open a terminal in this folder.
3. Run: python main.py
4. Enter an amount, then yes or no for another network.

## Test table

| # | Input (amount, other network) | Python output | App output |
|---|-------------------------------|---------------|------------|
| 1 | 10, yes | Fee: 1, Total: 11.0 | Fee GH₵1.00, Total GH₵11.00 |
| 2 | 100, no | Fee: 1, Total: 101.0 | Fee GH₵1.00, Total GH₵101.00 |
| 3 | 800, yes | Fee: 10.0, Total: 810.0 | Fee GH₵10.00, Total GH₵810.00 |
| 4 | 2000, no | Fee: 30.0, Total: 2030.0 | Fee GH₵30.00, Total GH₵2030.00 |
| 5 | -5, no | Invalid amount | Invalid amount |

## Reflection
I can still see my python code underneath the application: the fee tiers, the extra 2 cedis charge above 500, and the total calculation, while input() and print() became form fields and a result card. The app never gave a different answer from my python, only a formatting difference , since it showed 1.00 cedi instead of 1; I found this by comparing outputs. Lovable added a reset button, cedi symbol, empty field check and styling I did not ask for; none was wrong, though some were unnecessary . Ghanaian mobile money users could use it, but i would need real network fee rates first.








