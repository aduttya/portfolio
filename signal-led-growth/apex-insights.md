---
layout: slg
kind: case
permalink: /signal-led-growth/in-practice/apex-insights/
title: "Signal-Led Growth in Practice: Apex Insights"
short: Apex Insights in practice
h1: Apex Insights.
dim: From GT3 searches to paying drivers.
lede: GT3 teams fill their seats with drivers who pay to race and sponsors who fund them. The question was whether Google searches reaching Apex Insights could show that demand, and lead to real drivers and sponsors looking for a seat this season.
description: How four months of Google search data from Apex Insights showed the demand for GT3 seats, and led to drivers and sponsors that teams are publicly looking for.
case_study: /work/apex-insights/

# In practice template. Every block below is optional: a stage with no data is left out.
# Collect and Filter numbers come from Search Console for apexinsights.racing + apexinsights.xyz
# (real traffic Aug to Dec 2026): 1,107 queries, 6,449 impressions. views = page share of all
# impressions, buyers = page share of the 23 kept queries (a query can reach several pages).
stats_flow: true
stats:
  - n: "1,107"
    l: searches that found the site
  - n: "23"
    l: searches from likely buyers
    drop: 98% filtered out
  - n: Drivers
    l: and sponsors found in public
  - n: Teams
    l: asking for them

brief:
  objective: Help GT3 teams find the people who want their seats.
  reach: [Paying drivers, Sponsors]
  serve: GT3 teams

collect:
  heading: The page almost nobody saw held the buyers.
  caption: Share of every time Google showed the site, and of the 23 buyer searches. Four months of data, August to December 2026.
  pages:
    - path: /what-is-gt3
      label: General guide
      views: 32
      buyers: 17
    - path: /what-is-gt3/team-economics
      label: What a seat costs
      views: 1
      buyers: 57
      pick: true

filter:
  heading: Three groups survived the filter.
  total: "1,107"
  kept: "23"
  kept_pct: 2
  set_aside: [General interest, Salary curiosity, AI chat fragments]
  caption: Bar length shows how often Google showed the site for each search. Nobody clicked.
  kept_n: 23
  clusters:
    - name: Cost of entry
      line: People pricing a GT3 seat or season.
      want: What a seat or season costs
      example: how much does it cost to race in gt3
      chip: Asked in 4 languages
      pick: true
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
      want: How to become a GT3 driver
      example: how to get a gt3 allocation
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
      want: Whether GT3 is worth the money
      example: is there money in it
      queries:
        - { q: "gt world challenge prize money", n: 2 }
        - { q: "is it profitable", n: 1 }
        - { q: "is there money in it", n: 1 }
        - { q: "which luxury sports car is the best choice for buyers who value motorsport credibility?", n: 1 }

find:
  heading: People looking for a seat or a sponsorship right now.
  text: Google shows what was searched, never who. Each group became a description, and an AI search found people saying the same thing in public.
  notes:
    - cluster: Cost of entry
      text: Returned articles about GT3 costs, not people asking. Cost questions are answered by content, so content comes back. Describe the person, not the topic.
    - cluster: Commercial case
      text: Returned mostly drivers pitching sponsorship. Only one business question came back, and it is older than the rest. This group needs a sharper description next round.
  people:
    - name: James Wareing
      aim: British GT 2027
      who: GT Cup driver in a Ginetta GT4
      said: Working towards competing in the British GT Championship in 2027.
      about: Actively seeking partners and sponsors to fund it
      cluster: Path in
      source: LinkedIn
      date: Nov 2026
      url: https://linkedin.com/in/james-wareing-47ba99399
    - name: A Bronze rated rookie champion
      aim: British GT4 2027
      who: 2025 Ginetta GT Academy rookie class champion
      said: Seeking team partners and marketing partners to join a professionally-run campaign.
      about: British GT4 in 2027, funded by a group of brand partners
      cluster: Path in
      source: Shrimpton Racing
      url: https://www.shrimptonracing.com/portfolio/turkington-shrimpton-british-gt4-2027
    - name: A 2025 Italian GT3 champion
      aim: GT World Challenge Europe 2027
      who: Raising partners on a sponsorship platform
      said: In 2027 I am aiming to start in the GT World Challenge Europe.
      about: Funding a full season seat, 15 races
      translated: true
      cluster: Path in
      source: findasponsor
      url: https://www.findasponsor.de/sponsoring-profil/?id=1970
    - name: A GT4 European vice champion
      aim: A step up to GT3 in 2027
      who: First GT3 race in September, a podium on debut
      said: Bring together the budget needed to make our ambitions real.
      about: Raising his 2027 budget, with GT3 as the next step
      translated: true
      cluster: Path in
      source: LinkedIn
      date: Oct 2026
      url: https://www.linkedin.com/feed/update/urn:li:activity:7521462214365507584
    - name: A transport manager
      aim: Whether sponsorship pays
      who: Asking business owners on LinkedIn
      said: Do you have an expectation of what return you require and how you measure that return?
      about: Whether motorsport sponsorship pays
      cluster: Commercial case
      source: LinkedIn
      date: Jun 2026
      url: https://www.linkedin.com/posts/brendon-claridge-261722152_whats-everybodys-opinion-on-motorsport-activity-7469569131588034560-rERN

engage:
  heading: The same seat, from both ends.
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
    - { person: "James Wareing", teams: ["Storm Motorsport"] }
    - { person: "Bronze rated rookie champion", teams: ["Storm Motorsport"] }
    - { person: "2025 Italian GT3 champion", teams: ["Schubert Motorsport", "Koopman Racing"] }
    - { person: "GT4 European vice champion", teams: ["Schubert Motorsport", "Mühlner Motorsport"] }
    - { person: "Transport manager", teams: ["Team RJN"] }
  close: Every team here is asking, in public, for the kind of people Apex can already name.

# refine: add once conversations have happened.
#   heading, text, and items: [ { asked, became } ] for questions that became pages.

faq:
  - q: Where does the search data come from?
    a: From Google Search Console, a free Google tool that lists every search a website appeared for and how often. It does not need the site to rank first or win the click.
  - q: Why not use a keyword tool instead?
    a: Keyword tools only list searches popular enough to measure. Every search that survived the filter here was too small for that, yet each one came from someone pricing a GT3 seat or working out how to get one.
  - q: Are the people found the same people who searched?
    a: No. Google never says who searched. The searches describe a need, and an AI search then finds people stating that same need in public, on LinkedIn, team sites and sponsorship platforms.
  - q: How much data did this need?
    a: About four months, August to December 2026. That was 1,107 different searches, of which 23 came from likely buyers.
  - q: Does this work outside motorsport?
    a: It works wherever buyers search before they buy. The site needs pages built around the problems buyers have, then the same steps, starting with Aim.

lesson: The website's largest audience and its most valuable audience were not the same people. Reading the one page almost nobody saw showed where the business is.
---
{% comment %}
TODO before going live: add a refine block in the front matter (what happened next).
Which of these teams or people were contacted, how, and what the conversations showed.
{% endcomment %}
