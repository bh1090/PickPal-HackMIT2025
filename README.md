# PickPal
### Autonomous Generative Search Agent for Product Research

## Overview

Product research often involves navigating fragmented information across dozens of browser tabs. PickPal is an AI-powered agent designed to streamline this process, shifting the user journey from manual searching to intelligent discovery.

The tool aggregates reviews and discussions from various sources (such as Amazon, Reddit, and independent blogs) and applies specific AI sentiment analysis and summarization pipelines to generate:
* The top 3 recommended products for a specific query.
* A calculated, unbiased "trust score."
* Concise pros and cons per product, distilled from real user experiences without marketing bias.

## Problem Definition

* **Pain Point:** Shoppers invest significant time reading disparate reviews, blog posts, and forum threads to make informed decisions.
* **Target Users:** Consumers researching specification-heavy items such as consumer electronics, appliances, and skincare.
* **Market Gap:** Traditional comparison sites often prioritize affiliate revenue over transparency, or they overwhelm users with unorganized lists of options.

## Solution Concept

PickPal acts as an autonomous agent that scrapes reviews and discussions to recommend the top products with synthesized pros/cons and a trustable overall score.

Instead of presenting lists of raw reviews, the system uses Large Language Models (LLMs) to synthesize thousands of opinions into concise, actionable recommendations, effectively reducing research time from hours to minutes.

## Core Features (MVP)

* **Natural Language Search:** Accepts complex queries (e.g., "Best wireless earbuds under $150 with noise cancellation").
* **Data Aggregation:** Fetches data via Amazon APIs and Reddit threads (includes mock data fallback for demonstration purposes).
* **Sentiment Analysis & Scoring:** Aggregates star ratings and text polarity to generate a composite score.
* **Ranked Recommendations:** Displays the top 3 products, each featuring:
    * Overall Trust Score.
    * Summarized Pros & Cons.
* **Clean UI:** Minimalist interface focused on search intent and result clarity.

**Future Roadmap:**
* Price range filters.
* Brand preference weighting.
* Feature-specific weighting (e.g., prioritize battery life over sound quality).

## Tech Stack

**Frontend**
* React (User Interface)

**Backend**
* Flask / FastAPI (Query handling, orchestration)

**AI & NLP**
* **Sentiment Analysis:** HuggingFace (DistilBERT/BERT) or OpenAI API.
* **Summarization:** GPT-4 or extractive summarization models.

**Data Pipeline**
* Live scraping (Python/BeautifulSoup).
* Pre-processed JSON datasets for demonstration stability.

## User Journey

1.  **Input:** User enters a natural language query (e.g., "Best standing desk for small spaces").
2.  **Retrieval:** Backend orchestrates a search to fetch relevant product reviews.
3.  **Analysis:** The AI pipeline performs sentiment analysis and calculates a composite score for identified products.
4.  **Presentation:** The UI renders three product cards containing:
    * Calculated Score.
    * Synthesized Pros & Cons.
    * Executive Summary of the product.

## Key Differentiators

* **Efficiency:** Reduces time-to-decision by automating the research and synthesis phase.
* **Objectivity:** Unlike affiliate blogs, results are derived from aggregated user sentiment rather than sponsored content.
* **Clarity:** Transforms unstructured review data into structured, human-readable summaries.
