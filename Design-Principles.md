## Cosolvent is a B2B system that must reach most of a defined population

Unlike consumer oriented services, Cosolvent must serve most or all of the target population. It cannot simply offer the service and count how many sigh up. It needs to reach out and recruit a critical mass of the target population in order to be the comprehensive solution it is intended to be. 

That means that it has to be:
1. Very easy for users to onboard and operate
2. It has to be attractive and inspiring to a very specific population in each potential application
3. It must be efficient with every participant's time. Time is money.

A lot of the responsibilty for meeting this criteria will fall on whoever decides to use Cosolvent as a platform. However, the Cosolvent design process needs to keep this at the front of its mind. If there are alternative ways of doing things, favor the one that will be most exciting and will be most helpful to the ultimate application developers.

***

## An LLM-based system can miss things but still be valuable

If a human tries to perform complex search and evaluation functions, they make lots of mistakes. They may not look widely enough. They may not be meticulous enough. They may not understand and properly value what they read or find. If they have to repeat the exercise, they probably won't do it exactly the same way.

Traditional software systems don't behave like that. They will do exactly what their code dictates. Repeatably. Every time. The goal is to perfectly perform the task for which it is programmed.

I envisage an LLM-based tool that does summarization, organization, presentation to its best ability ... but is not expected to be perfect or perfectly repeatable. Sort of a human approach on steroids. I see that as a feature, not a bug. In other words, it can be very powerful, cheap and easy to use ... but its results aren't expected to be perfect ... just very useful and good.

If we adopt this philosophy, my hypothesis is that we can have a system that runs almost entirely by LLM prompts. That would accomplish two goals:

1. The underlying Cosolvent system can be made more generic with fewer application-driven hard-coded assumptions.
1. As LLMs improve, we can improve Cosolvent's performance simply by swapping out an existing LLM for a newer and better one. This means that we should design Cosolvent so the system adopter can swap LLMs for various tasks as easily and quickly as possible.

***

## Cosolvent is a Decision Support System, NOT a Decision Making System

Most traditional software systems have an explicit design goal and performance objective. They want to perform an action or reach a decision.

The application areas I am interested in are inherently much murkier and messier. Those are reserved for human decision makers who (hopefully) can be held accountable for the choice that is made.

Cosolvent should not.try to usurp that human responsibility. It should do everything in its power to set the table for the human to decide. That might involve bringing 3, 10 or 20 possible options to the human's attention. It might even apply some sort of scoring or ranking, as long as its criteria is openly stated. However, the final choice and actions are for the human decider to make.

***

## The User Gets the Last Word

When an LLM takes user data to construct a summary, story or data structure, the user that is the source of the data gets to veto that usage. The system design may not offer the capability for the user to make specific edits, but the user should retain the option to prevent its use or display to other users.

As the system gains maturity, I hope that some LLM prompts may offer users a way to put general restrictions or emphasis on the way the data is used. For example, a farmer who uploaded a set of photos and web pages about their farm, may be given a way to put one or more simple instructions in plain language to guide the profile generation:

e.g.

"Don't show or mention my family or my dog if they appear in photos"

"Emphasize the modern new farming equipment that I am using"

etc.

Possibly these additional requests would be appended to the standard profile generation prompt that is applied by default to every user.
