This code exercise was interesting and challenging, as it provided a very simple set of requirements but requires a variety of integration interfaces. Thank you for inviting me to tackle it and for your review of it now!

## Context
Since I've been developing on in-house projects for most of the past 10 years, I didn't have a go-to environment for spinning up a new project locally. One of the results of that is the use of Lando and which is the primary focus of the main [ReadMe for the project](https://github.com/woodseowl/legobuildersworkshop). I think I'm a fan and would recommend checking it out by installing this project.

I also haven't done any significant custom module development since Drupal 6, so digging into my options for delivering on this exercise had me both cutting my teeth on D8 code and development practices and looking closely at "build versus buy" kind of choices for the Stripe integration. Ultimately it was a hybrid approach that I took even with the module integration, which is documented in the [ReadMe for the module](https://github.com/woodseowl/legobuildersworkshop/tree/master/web/modules/custom/lbw_donation/).

## Process
I have a long background in agile project management, so I used the [GitHub project](https://github.com/woodseowl/legobuildersworkshop/projects/1) kanban board and issues/milestones to track lightweight stories across a couple "releases". The "Done" column roughly documents the work in the order I tackled it.

One of the challenges for me in this exercise was deciding what technology to use for Stripe integration. There are multiple options in Drupal and with Stripe. Taking an agile approach to that, I tried to make just-in-time decisions and refactor as I went. This meant even rudimentary Behat testing was useful to me to prove that I hadn't broken anything as I reworked. All of the tests remain in the committed code, but if this were production I would retool these. Similarly, there are test files in the module that exist because I used them as a learning process for myself with Drupal module development.

Another approach I decided to use was focusing on customer value and delivering an MVP as early as possible. This was what motivated me to put this in the context of "LEGO Builders Workshop", which is a semi-fictional project based on some things my son and I have done with LEGO. Ideally I would have used that more to build out a sense of personas and use cases to test the implementation. 

## Thoughts
There should have been a module for this. Stripe is a great tool and I've seen it in use on places like Humble Bundle where the interface is super slick. The current options for Stripe modules is disappointing, if promising. If I had a true customer use case for this work where I could prove it in production, I would be inclined to connect with the other module developers to see how I could contribute back.

Since my work on the module needed to address that gap, I ended up not working on the front end experience much beyond configuration of the templates. Going forward on [Issue #9](https://github.com/woodseowl/legobuildersworkshop/issues/9) I would complete the experience of having buttons for different donation levels or a custom amount. I think they would look great as calls-to-action to have $2, $5, and such just be one-click kind of experiences. Similarly in [Issue #11](https://github.com/woodseowl/legobuildersworkshop/issues/11) I would have focused on getting CSS applied to for the form to look great.

I also want to point at two of the "extra credit" activities that I assessed and consider "delivered":

#### Track transaction status in Drupal
Once I was delivering Stripe charges successfully, I reassessed this requirement. The exercise description states that the "client already uses Stripe for processing payments at their events." This would be the kind of situation where I would work with the client (or client representative) to discuss the motivation for the requirement. What I see is that the Stripe interface for reviewing transactions is excellent, I configured Stripe Checkout to capture all of the information that was required and that is available in the Stripe dashboard. Since the client already has transactional activity they are tracking in Stripe, it seems to me that it would be better to continue to provide them with a single view into their transactions and assure it is configured so they can easily break it down by type of activity. Given the mission of ThinkShout to support the mission of your clients, it seems best to save them the cost of developing a second dashboard. Of course, this statement does not have a broader context and would merit a discussion with the client.

#### Use AJAX to validate the form inputs
The solution as delivered is made of two functional elements: a "donation_amount" field and the Stripe Checkout button(s). The Stripe Checkout provides client and server-side validation for all of the fields collected and delivered to Stripe other than donation_amount. The donation_amount field is provided as a 'number' field and comes out-of-the-box with client-side formatting limits and server-side validation. The remaining surface area for validation via AJAX was very minimal. Considering value for effort, I think that the intent from a customer-value perspective was largely met.

Admittedly, the true customer value in this exercise is the demonstration of skills and I traded one (value stream analysis) for another (JavaScript integration). Also, I still see a gap in what I delivered when it comes to security, though the baseline form management helps.

## Conclusion
Any project has more to be done. I'm looking forward to discussing details in any aspect of this work.