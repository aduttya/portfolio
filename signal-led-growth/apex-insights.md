---
layout: slg
kind: case
permalink: /signal-led-growth/in-practice/apex-insights/
title: "Signal-Led Growth in Practice: Apex Insights"
short: Apex Insights in practice
h1: Apex Insights.
dim: From GT3 seat searches to people with the same need.
lede: GT3 teams have seats to fill, and they need the drivers and sponsors who pay for them. The question was whether the searches Apex Insights collects could show that demand, and point to people who have it now.
description: How 16 months of Google Search Console data from Apex Insights showed the demand for GT3 seats, and how a search for people with the same need found drivers that teams are publicly looking for.
case_study: /work/apex-insights/

# In practice template. Every block below is optional: a stage with no data is left out.
stats_flow: true
stats:
  - n: "1,107"
    l: searches collected
  - n: "23"
    l: buyer signals after the filter
  - n: "5"
    l: people with the same need
  - n: "5"
    l: teams asking for them

brief:
  objective: Help GT3 teams find the people who want their seats.
  why: Show teams the demand exists, and find people who have it now.
  reach: [Paying drivers, Sponsors]
  serve: GT3 teams

collect:
  heading: The page almost nobody saw held the buyers.
  text: Google Search Console for apexinsights.racing and the earlier apexinsights.xyz, August 2025 to December 2026. The top queries were broad terms such as "gt3" (598 impressions) and "what is gt3" (317). The team economics page got under 1% of the impressions, but almost every query on it was about cost, pay, prize money or how to get in.
  pages:
    - path: /what-is-gt3
      impr: 2084
      queries: 134
      note: Generic page, almost no buyer intent
    - path: /what-is-gt3/team-economics
      impr: 51
      queries: 39
      note: Problem page, almost every query from a buyer
      pick: true

filter:
  heading: Three clusters survived the filter.
  text: The number after each query is its impressions over 16 months. None of them earned a click.
  clusters:
    - name: Cost of entry
      line: People pricing a GT3 seat or season.
      queries:
        - { q: "how much does it cost to race in gt3", n: 3 }
        - { q: "how much does it cost to run a gt3 team", n: 2 }
        - { q: "how much does it cost to get into gt3 racing", n: 1 }
        - { q: "how much will it cost in total", n: 1 }
        - { q: "how much does one cost", n: 1 }
        - { q: "how much is it in sgd", n: 1 }
        - { q: "fee ranges", n: 1 }
        - { q: "cuesta mucho dinero? (Spanish)", n: 1 }
        - { q: "biaya (Indonesian)", n: 1 }
        - { q: "berapa nominalnya (Indonesian)", n: 1 }
        - { q: "цена (Russian)", n: 1 }
    - name: Path in
      line: People working out how to become a GT3 driver.
      queries:
        - { q: "how to get into gt3 racing", n: 4 }
        - { q: "gt world challenge pro gold silver bronze", n: 2 }
        - { q: "which amateur racing championships are actually worth the entry fees? 2026", n: 2 }
        - { q: "how to get into gt3", n: 1 }
        - { q: "how to become a gt3 racer", n: 1 }
        - { q: "how to become a gt3 driver", n: 1 }
        - { q: "how to get a gt3 allocation", n: 1 }
        - { q: "futures amateur professional gap", n: 1 }
    - name: Commercial case
      line: People asking whether GT3 is worth the money.
      queries:
        - { q: "gt world challenge prize money", n: 2 }
        - { q: "is it profitable", n: 1 }
        - { q: "is there money in it", n: 1 }
        - { q: "which luxury sports car is the best choice for buyers who value motorsport credibility?", n: 1 }
  set_aside: Salary searches such as "how much do gt3 drivers make" were set aside as curiosity rather than buying. Fragments such as "yes tell me" and "do both" look like follow up turns from AI search, so they are not signals on their own. None of the queries that survived would appear in a keyword tool as worth targeting.

find:
  heading: Five people with the same need, right now.
  text: Search Console shows what people searched, never who. So each cluster became a description of the kind of person who would ask it, given to an AI search tool and kept to recent posts. The people it found are not the searchers. They have the same need, and they said so in public. Only people paying or raising money for a seat, or weighing up a sponsorship, were kept. Drivers chasing a factory drive or a scholarship were left out, because that is not what teams are selling.
  notes:
    - cluster: Cost of entry
      text: Returned articles about GT3 costs, not people asking. Cost questions are answered by content, so content comes back. Describe the person, not the topic.
    - cluster: Commercial case
      text: Returned mostly drivers pitching sponsorship. Only one business question came back, and it is older than the rest. This cluster needs a sharper description next round.
  people:
    - name: James Wareing
      who: GT Cup driver in a Ginetta GT4
      said: Working towards competing in the British GT Championship in 2027.
      about: Actively seeking partners and sponsors to fund it
      cluster: Path in
      source: LinkedIn
      date: Nov 2026
      url: https://linkedin.com/in/james-wareing-47ba99399
    - name: A Bronze rated rookie champion
      who: 2025 Ginetta GT Academy rookie class champion
      said: Seeking team partners and marketing partners to join a professionally-run campaign.
      about: British GT4 in 2027, funded by a group of brand partners
      cluster: Path in
      source: Shrimpton Racing
      url: https://www.shrimptonracing.com/portfolio/turkington-shrimpton-british-gt4-2027
    - name: A 2025 Italian GT3 champion
      who: Raising partners on a sponsorship platform
      said: In 2027 I am aiming to start in the GT World Challenge Europe.
      about: Funding a full season seat, 15 races
      translated: true
      cluster: Path in
      source: findasponsor
      url: https://www.findasponsor.de/sponsoring-profil/?id=1970
    - name: A GT4 European vice champion
      who: First GT3 race in September, a podium on debut
      said: Bring together the budget needed to make our ambitions real.
      about: Raising his 2027 budget, with GT3 as the next step
      translated: true
      cluster: Path in
      source: LinkedIn
      date: Oct 2026
      url: https://www.linkedin.com/feed/update/urn:li:activity:7521462214365507584
    - name: A transport manager
      who: Asking business owners on LinkedIn
      said: Do you have an expectation of what return you require and how you measure that return?
      about: Whether motorsport sponsorship pays
      cluster: Commercial case
      source: LinkedIn
      date: Jun 2026
      url: https://www.linkedin.com/posts/brendon-claridge-261722152_whats-everybodys-opinion-on-motorsport-activity-7469569131588034560-rERN

engage:
  heading: The same seat, from both ends.
  text: A separate search looked for teams, and found them asking in public for the same people. Matched loosely, the people with that need line up with the teams asking for them.
  teams:
    - name: Storm Motorsport
      ask: Seeking expressions of interest from funded bronze and silver grade drivers for both GT3 and GT4 opportunities.
      about: British GT 2027
      source: LinkedIn
      date: Oct 2026
      url: https://www.linkedin.com/posts/storm-motorsport_stormmotorsport-britishgt-gt3-activity-7518629984480190464-Nqbs
    - name: Schubert Motorsport
      ask: The available seats are only for self funded drivers interested in the full 2027 season.
      about: International GT Open 2027, BMW M4 GT3 EVO
      translated: true
      source: MotorsportMarkt
      date: Oct 2026
      url: https://www.motorsportmarkt.de/inserat/92124/schubert-motorsport-2027-international-gt-open
    - name: Mühlner Motorsport
      ask: Driver seats are available in the GT3 R for Kyalami.
      about: 24H Kyalami, January 2027, Porsche 911 GT3 R
      source: Team news
      date: Sep 2026
      url: https://www.muehlner-motorsport.com/news.php?article=race-with-m-hlner-at-kyalami-18&lang=en
    - name: Koopman Racing
      ask: 4 drivers, 3 seats open.
      about: Belcar Endurance 2027, BMW M6 GT3
      source: Driver sponsorship deck
      url: https://vandenbalck.racing/downloads/jamie-vandenbalck-sponsorship-2027.pdf
    - name: Team RJN
      ask: A new opportunity in British GT for brands looking to reach a highly engaged audience.
      about: British GT 2027, McLaren 720S GT3 EVO, seeking brand partners
      source: LinkedIn
      date: Oct 2026
      url: https://www.linkedin.com/posts/georgebray46_a-huge-undertaking-and-with-the-wonderful-activity-7518373534381948928-gN9M
  matches:
    - { person: "James Wareing", why: "Funding a British GT seat for 2027", team: "Storm Motorsport" }
    - { person: "Bronze rated rookie champion", why: "Funded British GT4 entry, needs a team", team: "Storm Motorsport" }
    - { person: "2025 Italian GT3 champion", why: "Funding a full GT3 season in 2027", team: "Schubert Motorsport, Koopman Racing" }
    - { person: "GT4 European vice champion", why: "Raising a budget to step up to GT3", team: "Schubert Motorsport, Mühlner Motorsport" }
    - { person: "Transport manager", why: "Weighing up whether sponsorship pays", team: "Team RJN, seeking brand partners" }
  close: Apex's searches showed the demand. The search found people who have it now. Every team on this list is asking, in public, for the kind of people Apex can already name.

# refine: add once conversations have happened.
#   heading, text, and items: [ { asked, became } ] for questions that became pages.

lesson: The website's largest audience and its most valuable audience were not the same people. Reading the one page almost nobody saw showed where the business is.
---
{% comment %}
TODO before going live: add a refine block in the front matter (what happened next).
Which of these teams or people were contacted, how, and what the conversations showed.
{% endcomment %}
