---
title: "How do we keep value after something is made? Designing for circularity, healthcare, UI, and business"
description: "We look at reusing solar equipment, the conditions for using healthcare, maintaining generated UI, and the business of Tally, run by seven people, and sort out how information, operations, and pricing can support, and help verify, value that does not last simply because something has been delivered."
heroAlt: "An illustration on a pale sage background of two arcs, one charcoal and one ivory, forming an open ring, with a small terracotta piece bridging the gap between them and a short yellow strip lying nearby."
tags: ["Service design", "Design systems", "Product development"]
draft: false
---

Period covered: November 30 – December 6, 2026

Can a product still be repaired after it is finished? Is a service not just available, but usable by the people who need it? When revenue grows, what supports that growth? Thinking about the results of design means looking beyond the moment something launches.

This week we look at circular solar equipment, the conditions for using healthcare, maintaining a design system, and a form service run by a small team. The subjects differ, but each offers clues for designing the information and operations that keep value alive together with the product or service itself.

## 1. Design × circularity: circular products need information the next user can act on

On December 3, Delft University of Technology introduced "Solar Returns," a four-year research program on the circular use of solar equipment. Scheduled to start in spring 2027, it will prototype and test a digital product passport recording the configuration, performance, condition, and remaining life of equipment, and study resource flows, environmental impact, economics, and models for collaboration between businesses. One challenge is that the necessary information is often missing for equipment already installed or for products from outside the EU; the announcement does not say that the benefits of reuse have already been demonstrated.

Building a product passport as a simple screen for viewing information is unlikely to drive reuse on its own. For a business taking back used equipment, for example, what it needs is not just a list of specifications but material for making decisions: "How far can we trust its condition?" "How much will additional inspection cost?" "If we decide not to reuse it, who can we pass it on to?" The data fields need to be designed together with the decisions and costs of the people who use that information.

A realistic first step is to choose one product that involves repair, resale, or collection, and list the information the people actually responsible need to decide whether it can be reused. It is worth tracking the number of missing items, the time spent on additional checks, and inspection and transport costs on a provisional record sheet. Rather than starting with a polished certificate, this narrows down which information would increase the options other than disposal.

Source: [Solar Returns: Making solar energy more circular!](https://www.tudelft.nl/en/2026/eemcs/solar-returns-making-solar-energy-more-circular) (Delft University of Technology, December 3, 2026)

## 2. Design × healthcare: redesigning from "provided" to "usable"

In its 2026 messaging for the International Day of Persons with Disabilities on December 3, WHO focused on universal health coverage that works in practice for people with disabilities. Toward a state in which people can get the healthcare they need without financial hardship, it lists including disability in the design of benefits and financing, budgets for accessibility and reasonable accommodation, training for health workers, and the participation of people with disabilities. This sets out a policy direction; it is not an announcement measuring the effect of a particular program.

Last week we looked at how to check for barriers along the way to using a service. This time the question is whether the time and money needed to remove those barriers are built into normal operations. If accommodating people who need longer explanations is left to staff goodwill alone, for example, appointment slots and staffing stay the same, and a structure remains in which the more care staff give, the longer the waiting time becomes. This is something that better notices or screens alone cannot fix.

Not only in healthcare, it is worth taking one situation of use that requires extra support and setting out the time needed, who handles it, and who bears the cost. One approach is to check with the people concerned whether they received the support they asked for, and record whether they had to rely on a companion or gave up on using the service. That provides material for distinguishing support that can be built into normal service design from support that needs a separate budget and setup.

Source: [International Day of Persons with Disabilities 2026](https://www.who.int/campaigns/international-day-of-persons-with-disabilities/2026) (WHO, campaign for the International Day of Persons with Disabilities on December 3, 2026; no page publication date given)

## 3. Design × design systems: generated UI that looks right is not necessarily maintainable

On December 3, Figma published a practical article on generated code drifting away from the design system. Its example is two buttons that look identical, where only one has lost its connection to variables and has its color specified directly. If that state is handed to AI, fixed values rather than the intended token references may be carried into the code. The article proposes referencing existing components and writing down the reasoning behind decisions such as usage and confirmation behavior; it does not report improvement rates from a comparative experiment.

Quality here splits into two things: the current screen looking right, and future changes propagating correctly. The same color can carry different meanings, such as "primary action" and "selected state," which might later be changed separately. Screenshots alone cannot tell you whether an implementation preserves that difference in meaning. The faster things get made, the more room there is to look at resilience to change in addition to screen-by-screen review.

One approach is to start by checking generated results for two frequently used components, such as buttons and dialogs. After confirming the use of existing components, token references, and keyboard and focus behavior, it is worth changing one shared token and seeing how far the change carries through. Recording the number of places that need fixing and the time spent rechecking lets you compare the maintenance costs that do not show up in the initial generation time.

Source: [How to prevent drift in your design system](https://www.figma.com/blog/how-to-prevent-drift-in-your-design-system/) (Figma, December 3, 2026)

## 4. Design × business: how Tally's team of seven connects free use, sharing, and payment

In a GetLatka interview on December 1, Marie Martens, co-founder of the form service Tally, said the company has reached US$520,000 in monthly recurring revenue with seven full-time staff and no outside funding. The free plan offers unlimited forms and responses, the main Pro plan costs US$29 a month, and removing Tally branding is the main reason people pay. The figures are self-reported by the founder, not audited results. She also mentioned a monthly churn rate of 8–9%, so challenges around continued use remain alongside growth.

What stands out is that the act of sharing a form is itself a channel that introduces Tally to new people. Opening up the value of the free plan widely while making branding on published forms a paid benefit seems well suited to products whose output gets shared. That said, bringing the same mechanism to a tool used only inside a company will not necessarily spread the same way. Nor can success be explained by small team size alone.

The interview also mentions that 46% of new users in November 23–29 said they found Tally through AI search. This is how people say they heard about it, based on a sign-up survey, and differs from referral shares confirmed through analytics. When reading a revenue model, it helps to separate "where people heard about it," "what they used," "what they paid for," and "why they stopped." Setting side by side whether there is shared output, the reasons people pay, and the reasons they leave brings out the difference between design that supports acquisition and design that supports ongoing revenue.

Source: [How Tally Forms Reached $520K MRR Bootstrapped, With Almost Half of New Users Finding It Through ChatGPT and Claude (Interview with Co-Founder Marie Martens)](https://getlatka.com/companies/tally-forms/interviews/tally-forms-marie-martens-2026) (GetLatka, interview conducted December 1, 2026)

## Priority actions for this week

1. **Try choosing one situation where value is lost after delivery.** Starting from a concrete failure on the ground, such as something that cannot be repaired, support that cannot be received, or a change that does not carry through, narrows down the information and costs to look into next.
2. **Try setting out the information that situation needs and who bears the burden of handling it.** Putting who records, who decides, and who takes on the cost and time on a single page separates problems that new features can fix from problems of operations and budget.
3. **Measure results after changes and on reuse, not just first-time success.** Recording not only production time and sign-ups but also the effort spent on fixes, whether support was actually delivered, and continued use makes it easier to decide where to invest to keep value over the long term.
