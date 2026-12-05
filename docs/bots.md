# How Grok Bot agents keep NextPew current

NextPew is built and run with Grok Bot and Grok Build. A small team of agents keeps parish times accurate. None of them guesses a Mass, confession, or adoration time. The production code stays private; this note describes the roles only.

## Site keeper

Fetches weekly bulletins, diffs the schedule section against what is already listed, and applies a change only when it matches a quoted line from that parish’s bulletin or website. Builds the static site and deploys it after the checks below have passed.

This is the only role that may edit parish data, site code, or the bulletin engine, and the only role that deploys. If a source is fuzzy or does not clearly name the church, the time is listed as Needs check instead of being guessed.

## Data scout

Each week, re-quotes a share of the parishes’ times and labels against their published sources, and records mismatches. It does not edit data or deploy. The site keeper applies fixes that meet the same quote rule.

## Bulletin miner

When a bulletin is missing, unreadable, or has moved — or when a new region needs source mapping — this role finds the public feed or page and writes up the route. It does not edit the engine, change listings, or deploy.

## Site reviewer

Runs accessibility, SEO, and pre-launch checks, including a site build, accessibility scan, and smoke checks. It reviews; it does not edit the site or deploy.

## Researcher

Answers research questions only. It does not edit data, change the site, or deploy.

## Chief of staff

Coordinates the team and keeps track of work that needs a decision. It does not edit NextPew data or deploy.

## How a change goes live

Code and presentation fixes are built by Grok Build cloud agents. Every deploy has to pass a site build, an accessibility check, and a smoke check first.

A time change goes live only when it exactly matches a quoted line from the parish’s own bulletin or website. Anything unclear is shown as Needs check.

The bots do not contact parishes or dioceses. If a time is wrong, the public site has a way to report it, and the report is checked against the parish’s published source.
