As I (Jeff) work on implementing Twilio functionality (initially for texting [SMS]), it occurs to me that there are one-time dev-tooling and other "setup" steps that aren't part of the code, so if we can't document that somewhere, we create knowledge gaps in the team.

That line of thought prompted me to also think about the benefits of being able to document the "big picture" about a ****feature****--along the lines of what a README file does at the application level.

One option could be adding a section for each feature in the README, but I can see that quickly making the app-level README become too big--and that would quickly defeat its purpose of providing an overview of the app.

I'm thinking that a better option could be creating separate markdown files (at the root of the project) to provide an overview/description of each feature. (We could also add links to each feature document in the README to serve as a simple Table of Contents to those details.)

So, for Mindery, we could have (at the root level):
 
* ****README.md**** - the existing app-level overview
* ****Twilio.md**** - description of Twilio integration (updated as we add more to it: Whatsapp, Telegram, etc.)
* ****Reminders.md**** - description of the core reminders functionality, including ERD, maybe some sequence diagrams, etc.
  * This one may need to be multiple documents because this is a huge topic
* ****next feature.md****
* ****next feature.md****
* etc.