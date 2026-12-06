---
layout: slg
kind: stage
stage: filter
permalink: /signal-led-growth/filter/
title: "Filter: Finding Buyer Signals in Google Search Console"
short: Filter
h1: Filter.
dim: Separate buyer signals from everything else.
lede: This is the stage most people skip, and the one where the value is. There is no universal filter for Search Console and no prompt that will do it for you. You have to read the data against your objective.
description: Stage three of Signal-Led Growth. A five step way to pull buyer signals out of Google Search Console, including the long tail and AI search follow up queries most teams never see.
---

## 1. Pull everything, not the top 1,000 rows

The Search Console interface stops at 1,000 rows. The API, or a connector like Search Analytics for Sheets, gives you every query and page pair for up to 16 months. The signals are in the rows the interface hides.

## 2. Start from your problem pages, not from the query list

Group queries by the page they appeared on. Your stage two pages act as a first filter. On Apex Insights, the team economics page received under 1% of the site's impressions (51 of 6,449), but those 51 came from 39 different queries. Nearly every one is someone weighing whether to put money into GT3.

## 3. Remove what cannot be a signal

- Brand searches for your own name
- Navigational searches for other people's names, such as driver or company names
- Coincidences. On Apex Insights the query "gt3 oglaševanje d.o.o" had 90 impressions. It is a company name that happens to contain "gt3". High numbers, zero meaning.

## 4. Keep the long and the odd

The most valuable queries are often seen once. Keep anything with problem language, such as cost, price, how to, worth it, versus, alternative, hiring, jobs, or a role and a situation in the same query.

Watch for queries that read like a sentence from a conversation. On Apex Insights these appeared against the economics and business pages:

- is it profitable
- how much will it cost in total
- how much is it in sgd
- which amateur racing championships are actually worth the entry fees? 2026

These look like follow up questions typed into AI search, which now surface in Search Console. They are some of the clearest statements of intent you will find.

## 5. Group what is left into named clusters

Give each cluster a plain name tied to your ICP. For Apex Insights, three clusters came out of more than a thousand queries.

- **Cost of entry.** People pricing a GT3 season or seat.
- **Path in.** People asking how to become a GT3 driver or get an allocation.
- **Commercial case.** People asking whether GT3 is profitable or worth the investment.

## Where AI helps and where it does not

Asking an AI model to "find the buyer queries" in a raw export rarely works. It has no view of your objective and tends to favour the high volume terms. Use it after you have filtered, to cluster, translate and summarise. You stay responsible for deciding what counts as a signal.
