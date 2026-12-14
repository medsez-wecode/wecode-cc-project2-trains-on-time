# Are the Trains on Time?

> WeCode Coding Club Project 2 · Data engineering

## The idea

Finnish trains share their timetables and their real arrival and departure times as open data. Anyone can use this data for free.

In this project we build a small **data pipeline** together: a chain of steps that moves data from a source to a place where people can use it. Every morning our pipeline collects the train data, cleans it and answers three questions:

- Which train lines are late most often?
- At which stations?
- At what time of day?

## What we will build

- A **collector** that downloads one day of train data
- A small database (DuckDB) with three layers:
  - **raw:** the data as it comes
  - **staging:** clean data, one row for each stop of each train
  - **mart:** one table for each question
- **Quality checks**, for example: no missing times, no train counted twice
- A **daily run** with GitHub Actions, every morning
- A **dashboard** with our answers

## One pipeline, many owners

This is a team project. Nobody builds the whole pipeline alone. Every part has an **owner**: one person or a pair. The parts work like a relay race: each part takes what the part before it gives.

| Part | What the owner builds | Uses | Gives |
|---|---|---|---|
| Collector | Downloads one day of trains and saves it as it is | Digitraffic | raw files |
| Stations | Station names and codes, and the list of trains we study | Digitraffic | `stations` table |
| Cleaning | One clean row for each stop of each train | raw files | `staging.stops` |
| Question: lines | Which lines are late most often | `staging.stops` | `mart.late_by_line` |
| Question: stations | At which stations trains get late | `staging.stops`, `stations` | `mart.late_by_station` |
| Question: time of day | At what time of day trains get late | `staging.stops` | `mart.late_by_hour` |
| Quality checks | Tests that stop bad data before it reaches the marts | all tables | a check report |
| Daily run | Runs all parts in the right order every morning | all parts | fresh data |
| Dashboard | Shows the three answers with charts | the mart tables | a web page |

A big team? Two people share a part. A small team? One person owns two parts.

### First we agree

Before anyone builds a part, the team agrees on the **tables between the parts**: their names, their columns and what each column means. We write this in `docs/contract.md`. Here is a first draft of the most important table.

`staging.stops`: one row for each stop of each train

| Column | Example | Meaning |
|---|---|---|
| `departure_date` | 2026-12-12 | the day the train started |
| `train_number` | 1 | the train number |
| `train_type` | IC | the type of train |
| `line_id` | R | the commuter line letter, if there is one |
| `station_code` | HKI | the station |
| `stop_type` | ARRIVAL | ARRIVAL or DEPARTURE |
| `planned_time` | 2026-12-12 08:00 | the planned time, in Finnish time |
| `actual_time` | 2026-12-12 08:04 | the real time, in Finnish time |
| `delay_min` | 4 | minutes late (a negative number means early) |
| `cancelled` | false | was this stop cancelled? |

We also agree on **one rule for "late"**, for example "3 minutes or more". Then all three questions count in the same way.

### Nobody waits

Every part can start on the first day:

- The collector saves **one sample day** in the repository first. Everyone works with this file.
- The question owners and the dashboard start with a few **made-up rows** that follow the agreement. When the real tables are ready, nothing else has to change.

### We check each other

- **The next part reviews you.** The owner of the part that uses your output reviews your pull request. The cleaning owner reviews the collector, the question owners review the cleaning, and the dashboard owner reviews the questions.
- **The agreement belongs to the team.** To change a table, open an issue and tag the owners of the parts that use it. Then change `docs/contract.md` in one pull request.

## Milestones

| Milestone | Done when |
|---|---|
| **M1 · Agree** | A sample day is in the repository, `docs/contract.md` is agreed and every part has an owner. |
| **M2 · Build the parts** | Every part works with the sample day and has tests. |
| **M3 · Join up** | The daily run goes from download to dashboard on its own, three mornings in a row. |
| **M4 · Tell the story** | The dashboard is online and the team presents three findings. Every owner can explain their part. |

## What you will learn

- **Code:** SQL, data modelling, data pipelines, data quality, automation
- **Teamwork:** agreeing on the tables between the parts, reviewing each other's work, building one thing together
- **Beyond code:** asking good questions and telling a story with data

## Tools

Python, DuckDB, SQL and GitHub Actions. Everything is free. We don't need a server or an API key.

Extra challenge for experienced members: rebuild the SQL layers with dbt.

## Data source

**Who:** Fintraffic, the company that manages traffic in Finland. It shares its data through an open service called **Digitraffic**.

**What:** every train in Finland. For each train: the train number and type (for example IC or commuter train). For each station on its route: the planned time, the real time and the delay in minutes. Cancelled trains and some delay reasons are included too.

**How much:** about 1,500 trains on one day, about 19 MB of JSON. Past days are available too, even from years ago. The data also includes freight trains, so we have to choose which trains we study.

**Price:** free. No account and no API key.

### The addresses we use

- Start here, one train on one day (IC 1 from Helsinki): https://rata.digitraffic.fi/api/v1/trains/2026-12-12/1
- All trains on one day (change the date): https://rata.digitraffic.fi/api/v1/trains/2026-12-12
- All stations with their names and short codes (for example HKI = Helsinki): https://rata.digitraffic.fi/api/v1/metadata/stations

### Good to know

- Times are in UTC. Finnish time is UTC+2 in winter and UTC+3 in summer.
- The API only answers compressed requests (gzip). Most tools ask for this automatically.
- Each request should have a **Digitraffic-User** header with our app name, for example WeCodeClub/TrainsOnTime.
- Full documentation: https://www.digitraffic.fi/en/railway-traffic/ and https://rata.digitraffic.fi/swagger/

### License

The data is free to use under the CC BY 4.0 license. Wherever we show the data (dashboard, slides, reports) we write:

Source: Fintraffic / digitraffic.fi, license CC 4.0 BY

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): milestones, small issues and one pull request per issue. You can work on your part at home or in the club. We meet to plan, join the parts, review each other's work and show what we built. We will add the issues when the project starts.
