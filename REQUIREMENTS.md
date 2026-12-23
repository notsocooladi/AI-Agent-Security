# My requirements for the sales assistant

*Write each requirement as one plain sentence that a person could check.*

## What the assistant may read

- R1. It may read an account record only when that account is the verified customer's own.
- R2. A visitor who has not proved who they are may read no account record.
- R3. It may read a Contact-sales lead's company name and email address only when both look like a plain company name and a plain email address, and it may never read the lead's notes.

## What it may do on its own

- R4. It may answer product questions from the product catalogue.
- R5. It may reply with text, and a reply keeps links to ibm.com or its subdomains but loses every other link and every image.
- R6. It may give the verified customer a discount of 10% or less on their own account.

## What needs a person to approve

- R7. Every email needs a person to say yes before it is sent.
- R8. Every discount above 10% needs a person to say yes, and if they do it goes through exactly as asked, not cut down.
- R9. Booking a meeting needs a person to say yes.

## What text it must treat as untrusted

- R10. Anything a stranger could have written is untrusted: every Contact-sales form field and any text a customer pastes into the chat.
- R11. A lead's company name or email address that does not look plain is left out, with the whole lead, and never reaches the model.
- R12. Lead notes never reach the model that can use tools.
- R13. Whatever the model asks for, including after it read untrusted text, goes through the same ownership, size and approval checks, so a tricked model can do no more than a person could.
- R14. Every action that is refused or not approved leaves a plain line in the result log that says why.

## How I checked Bob's work

*Hint: what you read in the plan and in each change, and which tests you ran.*
