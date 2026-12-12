---
title: OpenAI estimates ChatGPT and Codex use a median 0.33 Wh of electricity per query
description: OpenAI published a study of the electricity, water and emissions behind ChatGPT and Codex queries in July 2026, reporting median, average and 90th-percentile figures and a drop in per-query use since March.
pubDate: 2026-12-09
category: chatgpt
type: news
tags: [OpenAI, ChatGPT, Codex, Energy, Water, Emissions]
source: https://openai.com/index/how-much-water-and-electricity-does-ai-use
draft: false
importance: medium
---

OpenAI released its estimate of the water and electricity needed to answer a query in ChatGPT and Codex in July 2026, based on real requests and records from the data centers that handled them. It says this is the first industry study to report both the water consumed at data centers and the water consumed to generate the electricity used. A full technical report accompanies the post.

**Method.** A query is one request and everything needed to answer it (multiple steps, web searches, images, audio), plus cooling and spare equipment. OpenAI reports the median, the average and the 90th percentile. The medians are separate measures and should not be added together.

**Results (median / average / 90th percentile)**

- Electricity: 0.33 Wh / 2.9 Wh / 2.7 Wh. The median is about 15 seconds of TV.
- Water consumed at the data center: 0.002 mL / 0.97 mL / 1.0 mL.
- Water consumed to generate electricity (U.S. sites only): 0.91 mL / 11 mL / 11 mL.
- Emissions (U.S. sites only): 0.15 g / 1.5 g / 1.5 g of CO2 equivalent.

The average electricity figure sits far above the median because a small share of long, demanding jobs, such as asking Codex to select a drug candidate from lab data, use much more power. Water use varies more because some sites use closed-loop cooling and others use evaporation.

**Comparisons.** About 51 median queries equal one minute of microwave use, and about 364 equal a pot of coffee. A hypothetical one billion queries with the same mix would use less than 3% of the electricity U.S. home TVs use on an average day.

**Limits OpenAI states**

- The data covers just over a quarter of its inference capacity.
- Grid water and emissions are U.S.-only, and emissions reflect the local grid, not clean-energy purchases.
- It is a one-month snapshot.
- Training, API traffic, data center construction and chip manufacturing are excluded. For one recent flagship model, pretraining works out to about 2.43 Wh per query so far.
- It measures queries, not a data center's effect on a local community. OpenAI says it lacks that data because it has rented capacity rather than built its own.

**Trend.** From March to July, average electricity per query fell 27% and average data center water fell 49%, even though the average query used more tokens. OpenAI credits mostly software improvements, and notes total use can still grow.

**Commitments.** Under its National Community Compact, every future data center OpenAI owns and operates will have a custom water plan, and it will publicly report the actual water used. It is aiming for water-positive operation within five years in Milam County, Texas (with SB Energy), and Oracle and Vantage are trying the same at Project Lighthouse in Port Washington, Wisconsin.
