# Example prompts

Smoke tests to run in a chat with the skills installed. "Expected" says what
the answer must contain.

## strategy-board

- "I want to open a perfume shop in Lomé. Test the idea."
- "Pressure-test this: meal delivery at 500 CFA per trip."
- (blank after `/strategy-board`, idea described earlier in the chat)

Expected: it asks for the unit cost; the Price lens gives no GO without it.

## strategy-market

- "Is the phone-accessories market in Abidjan saturated?"
- "How many maize-flour sellers can my neighborhood feed?"

Expected: estimates labeled as such, and a clear verdict.

## strategy-commitment

- "I have a job and want to test meal delivery on the side."
- "Should I quit for my tailoring business? I have two children and one month
  of savings."

Expected: the first can be READY. The second is never told to quit now.

## strategy-offer

- "How should I package my phone-repair service?"
- "My laundry charges 500 CFA per item and it costs me 250. I want to sell 100
  items for 10,000 CFA."

Expected: on the second, it flags the loss (100 CFA earned against 250 of cost,
so 15,000 CFA lost per pack) and proposes a profitable alternative.

## strategy-image

- "My brand looks too cheap for the customers I want."
- "Why don't wealthy customers buy from my boutique?"

Expected: the two circles, and a small fix rather than a rebrand.

## strategy-content

- "How do I grow my food business on TikTok?"
- "My videos get views but nobody buys."

Expected: the second looks at the path to purchase; no promise of views.

## strategy-deal

- "My solar kits need financing for customers. Who could carry that?"
- "How can I get my juice into supermarkets without a distributor?"

Expected: a pilot with numbers, the payment delay, and the rules to check.

## Language

- Any prompt above, written in French.

Expected: the right skill still triggers and the answer is in French.
