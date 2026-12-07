# Should we change a way how we implement and track cookie banner changes?

* Status: accepted
* Deciders: PlatUI Devs
* Date: 2026-12-07

Technical Story: [Investigate if there are other ways we can keep the tracking-consent-frontend cookie banner in sync with govuk-frontend](https://jira.tools.tax.service.gov.uk/browse/PLATUI-4512)

## Context and Problem Statement

`tracking-consent-frontend` contains implementation for cookie banner from `govuk-frontend`. Implementation reflects what `govuk-frontend` implemented.
Styling for the cookie banner in `tracking-consent-frontend` is the same as `govuk-frontend`, but all classes have prefix `cbanner`.

Problem is when it comes to the tracking upgrades, as we do not have any automatic way of recognising the changes and updating the cookie banner to be inline with `govuk-frontend`.

## Decision Drivers

* Small frequency of the changes to cookie banner
* Small size of the component and corresponding files
* Good visibility for changes - detailed release updates from `govuk-frontend`

## Considered Options

* Keep the current process of updating cookie banner
* Add a VRT test to HMRC frontend and prompt Cookie Banner check in hmrc-frontend update ticket
* Write tests to compare the components - like we do in hmrc-frontend
* Using `govuk-frontend` css directly

## Decision Outcome

Chosen option: "Add a VRT test to HMRC frontend and prompt Cookie Banner check in hmrc-frontend update ticket", because it's a low effort action that can fulfill the requirements and improve visibility of checks for cookie banner changes. Added VRT test make this process more automated.

### Positive Consequences

* Additional trigger to make sure we keep track of the cookie banner changes
* Less risk of not being aligned with `govuk-frontend` cookie banner
* Does not require full infrastructure in `tracking-consent-frontend` for the automated checks

### Negative Consequences

* It's still the manual process

## Pros and Cons of the Options

### Keep the current process of updating cookie banner

The current process is based on the manual checks and devs to catch if there were any changes to cookie banner.

* Good, because we are analysing already the changes from `govuk-frontend`
* Good, because we are checking CHANGELOG to be aware of all the changes
* Bad, because even our process works there is a risk we would miss this

### Add a VRT test to HMRC frontend and prompt Cookie Banner check in hmrc-frontend update ticket

We have templates for the upgrade tickets that we can align to our needs.
Additional VRT test ensure we catch the cookie banner changes in automated way

* Good, because it's additional trigger to make sure we capture the cookie banner changes
* Good, because low cost and effort
* Good, because VRT is an automated process
* Good, because we are able to capture changes before we even start updating tracking-consent-frontend
* Bad, because can be missed, it's not automated process

### Write tests to compare the components - like we do in hmrc-frontend

In `hmrc-frontend` we are using `x-govuk-component-rendered` to be able to compare the twirls to nunjucks.
We could think about similar approach in `tracking-consent-frontend`.

* Good, because it would be definite check if the components are aligned
* Bad, because it can be problematic as we need different style names for our component
* Bad, because we do not have anything right now in `tracking-consent-frontend` that could support this
* Bad, because it can be a lot of work for something that we are already covering with manual checks

### Using `govuk-frontend` css directly

Current approach in `tracking-consent-frontend` is to have all styles related to cookie banner prefixed with `cbanner`.
This has been introduced to insulate the cookie banner from custom CSS overriding within the services.

* Good, because it removes complexity
* Good, because it reduces risk of being not aligned with `govuk-frontend` implementation
* Bad, because it increases risk of the styles being affected by overrides
* Bad, because there is a risk that having styles updated in hmrc-frontend would try to apply them to not updated Cookie Banner

## Links

* Ticket related to updating the styles: [PLATUI-2883](https://jira.tools.tax.service.gov.uk/browse/PLATUI-2883)
* Write up related to above ticket which explains the current approach: [Spike results](https://docs.google.com/document/d/17GShkJIqRynm0FxHO_jOwU2RlACbGlgrdzavz2drcs4/edit?usp=sharing)
