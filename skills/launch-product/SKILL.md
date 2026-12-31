---
name: launch-product
description: Write a ScoutSensei listing for the user's product and submit it for a launch week. Use when someone wants to launch, list or submit their product on ScoutSensei, or asks if it's ready to launch there.
---

# Launch a product on ScoutSensei

1. Call `whoami` and tell the person which account you're connected as. If the tools are missing, ask them to connect ScoutSensei first.
2. Call `my_launches`. If the product is already there, offer `edit_launch` instead of a second submission.
3. Get the facts: the website address, what the product does, who it's for and how it's priced. Read their website if you can. Ask only for what's still missing.
4. Call `launch_info` for the open weeks and the free places left in each.
5. Write the listing within these limits:
   - Name: 2 to 40 characters
   - Tagline: 10 to 70 characters, saying what it does
   - Description: 80 to 2,000 characters
   - One to three categories and at least one platform, from the values the tool accepts
6. Show the exact text, the week and its dates. Mention anything on the website that could hold up a review, such as a page that doesn't load or no clear statement of what the product is.
7. Call `submit_launch` only after they say yes to that text and that week.
8. Say what happens next: a person reviews it, nothing is public yet, and a logo can be added at the link the tool returns.

## Rules

- Use only facts from the person or their website. Don't invent customers, numbers, reviews or awards.
- Don't promise traffic, customers, a rank or a search position.
- Launching is free. Paid options never change rank. Mention them only if asked, with prices from `launch_info`.
- If a tool returns an error, pass on what it says and fix that. Don't submit again without a new yes.
