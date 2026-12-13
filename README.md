# Are the Trains on Time?

> WeCode Coding Club Project 2 · Data engineering

**Status: idea.** The team has not started yet. This page explains the idea. We will decide the details together.

## The idea

Finnish trains share their timetables and their real arrival and departure times as open data. Anyone can use this data for free.

In this project we build a small **data pipeline**: a set of steps that moves data from a source to a place where people can use it. Every day our pipeline collects the train data, cleans it and answers simple questions:

- Which train lines are late most often?
- At which stations?
- At what time of day?

## What we will build

- A script that downloads one day of train data
- A small database (DuckDB) with three layers:
  - **raw:** the data as it comes
  - **staging:** cleaned data
  - **mart:** tables that answer our questions
- Data quality checks, for example: no missing times, no train counted twice
- A GitHub Actions workflow that runs the pipeline every morning
- A simple dashboard with our answers

## The plan: 4 sessions

Each session is about 2 hours.

| Session | Goal |
|---|---|
| 1 | Explore the data, download one day and choose 3 questions |
| 2 | Build the raw, staging and mart layers with SQL and add quality checks |
| 3 | Run the pipeline every morning with GitHub Actions |
| 4 | Build the dashboard and present what we found |

## What you will learn

- **Code:** SQL, data modelling, data pipelines, data quality, automation
- **Beyond code:** asking good questions and telling a story with data

## Tools

Python, DuckDB, SQL and GitHub Actions. Everything is free. We don't need a server or an API key.

Extra challenge for experienced members: rebuild the SQL layers with dbt.

## Data source

Source: Fintraffic / digitraffic.fi, license CC 4.0 BY

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): one milestone per session, small issues and one pull request per issue. We will add these when the project starts.
