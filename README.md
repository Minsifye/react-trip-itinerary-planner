# AI Trip Itinerary Planner: A ReAct Agent That Plans, Self-Checks and Revises a Trip

An LLM agent plans a day-by-day vacation itinerary from traveler interests, dates, budget and weather and activity data. It then checks its own plan with evaluation functions and revises it with a tool-using ReAct loop until the plan passes every check and the traveler's feedback is addressed.

> This project is part of my learning journey in **Agentic AI** through the Udacity Agentic AI course. See [Learning Context](#learning-context).

---

## Table of Contents

1. [Overview](#overview)
2. [What It Can Do](#what-it-can-do)
3. [Architecture and Workflow](#architecture-and-workflow)
4. [Agents and Tools](#agents-and-tools)
5. [Tech Stack](#tech-stack)
6. [How It Works](#how-it-works)
7. [Setup and Installation](#setup-and-installation)
8. [Usage and Example](#usage-and-example)
9. [Concepts Used](#concepts-used)
10. [Design Decisions](#design-decisions)
11. [Testing and Evaluation](#testing-and-evaluation)
12. [Where Else This Pattern Can Be Used](#where-else-this-pattern-can-be-used)
13. [Limitations and Future Improvements](#limitations-and-future-improvements)
14. [Project Structure](#project-structure)
15. [Learning Context](#learning-context)

---

## Overview

A plain LLM can write a plausible itinerary but may invent events, exceed the budget, miscalculate the total, or schedule outdoor activities during a thunderstorm. This project shows how to make a planning agent trustworthy. It grounds the plan in real data, validates the output against explicit rules, and lets the agent fix its own mistakes with tools. The destination, "AgentsVille", and its weather and activity APIs are simulated.

## What It Can Do

- Validate trip details (travelers, interests, dates, budget) with Pydantic models.
- Generate a day-by-day itinerary as a validated `TravelPlan` object, using chain-of-thought prompting.
- Check the plan with six evaluation functions: dates, cost accuracy, budget, real events, interests, and weather compatibility.
- Revise the plan iteratively with a ReAct agent that can re-run evals, use a calculator, look up alternative activities, and return a final answer.
- Incorporate free-text traveler feedback (for example "at least two activities per day") and verify it was honored.
- *(Just for fun)* Narrate the final trip as audio.

## Architecture and Workflow

```mermaid
flowchart TD
    V([VacationInfo<br/>Pydantic-validated]) --> D[Fetch weather + activities<br/>mocked APIs]
    D --> IA[ItineraryAgent<br/>role + chain-of-thought prompt]
    IA --> TP1[/Initial TravelPlan/]
    TP1 --> EV{Evaluation functions<br/>dates · cost · budget · events<br/>interests · weather}
    FB([Traveler feedback]) --> RA
    EV -- failures --> RA

    subgraph RA[ItineraryRevisionAgent - ReAct loop]
      direction TB
      T[THOUGHT] --> A[ACTION: call a tool]
      A --> O[OBSERVATION]
      O --> T
    end

    RA -. uses .-> TOOLS[Tools<br/>run_evals_tool · calculator_tool<br/>get_activities_by_date_tool · final_answer_tool]
    RA --> TP2[/Revised TravelPlan/]
    TP2 --> EV2{Re-run all evals<br/>+ feedback check}
    EV2 --> OUT([Final itinerary])
```

## Agents and Tools

| Component | Responsibility |
|---|---|
| **ItineraryAgent** | Builds the initial plan from vacation info, weather and activities, using a role-plus-chain-of-thought system prompt. |
| **ItineraryRevisionAgent** | A ReAct agent (Thought → Action → Observation) that refines the plan using tools until it passes the evals. |
| `run_evals_tool` | Runs all evaluation functions on a plan and returns the failures. |
| `calculator_tool` | Evaluates arithmetic, because LLMs can be unreliable at sums. |
| `get_activities_by_date_tool` | Looks up alternative or cheaper activities for a date and city. |
| `final_answer_tool` | Returns the final `TravelPlan`. |

## Tech Stack

- **Python 3**, in a Jupyter notebook
- **OpenAI API** (`gpt-4.1` by default, `gpt-4.1-mini` and `gpt-4.1-nano` selectable)
- **Pydantic** for typed, validated data and LLM output
- **pandas** for viewing weather and activity data
- **json-repair** and **numexpr** for robust JSON parsing and the calculator tool
- **python-dotenv** for the API key
- Helper module [project_lib.py](project_lib.py) (chat agent wrapper, mocked weather and activities APIs, trip narration)

## How It Works

1. **Define the trip.** Traveler names, ages, interests, dates and budget are validated by Pydantic (`VacationInfo`).
2. **Gather data.** Weather and activity data for each trip date come from simulated API calls.
3. **Plan.** The `ItineraryAgent` reasons through the weather, interests and budget and returns a `TravelPlan`.
4. **Evaluate.** Evaluation functions check the plan and return a list of failures, if any.
5. **Revise.** The `ItineraryRevisionAgent` loops through Thought → Action → Observation. It runs evals, looks up activities, recalculates costs, and finishes with `final_answer_tool`.
6. **Verify.** The revised plan is re-evaluated, including a check that the traveler's feedback was incorporated.

## Setup and Installation

```bash
# 1. Enter the project folder
cd react-trip-itinerary-planner

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set your API key (export it, or put it in a .env file)
export OPENAI_API_KEY="your_key_here"

# 5. Launch Jupyter and run the notebook top to bottom
jupyter lab project_starter.ipynb
```

Notes:
- The notebook points the OpenAI client at the Vocareum proxy (`https://openai.vocareum.com/v1`) for Udacity keys. For a standard OpenAI key, remove the `base_url` line in the client setup cell.
- Change the model in the `MODEL = OpenAIModel.GPT_41` cell to trade quality for cost.
- The `%pip install` cell in the notebook installs the same packages if you skip step 3.
- The narration feature writes an MP3 and uses OpenAI text-to-speech.
- **Never commit `.env`.** A full run makes many LLM calls, so expect API costs.

## Usage and Example

The default trip, in the notebook:

```python
VACATION_INFO_DICT = {
    "travelers": [
        {"name": "Yuri", "age": 30, "interests": ["tennis", "cooking", "comedy", "technology"]},
        {"name": "Hiro", "age": 25, "interests": ["reading", "music", "theatre", "art"]},
    ],
    "destination": "AgentsVille",
    "date_of_arrival": "2025-06-10",
    "date_of_departure": "2025-06-12",
    "budget": 130,
}
```

Traveler feedback used for the revision step: *"I want to have at least two activities per day."*

The weather is clear (31 °C) on June 10, partly cloudy (34 °C) on June 11, and a thunderstorm (28 °C) on June 12. The plan must keep outdoor-only activities off the storm day. The notebook shows the initial plan, its evaluation results, the ReAct Thought/Action/Observation trace, and the final revised plan. Plan wording varies between runs.

## Concepts Used

| Concept | How it appears in this project |
|---|---|
| **Role-based prompting** | The agent is cast as an expert itinerary planner. |
| **Chain-of-thought prompting** | The prompt asks for step-by-step reasoning (analysis, then final output). |
| **ReAct (Reason + Act)** | The revision agent alternates Thought, Action (tool call) and Observation. |
| **Tool use** | Evaluation, calculator, activity lookup, and a final-answer tool. |
| **Evals and feedback loops** | Programmatic checks drive self-correction. |
| **Structured output** | Pydantic models (`TravelPlan`, `ItineraryDay`, `Activity`) validate the LLM's output. |
| **Grounding** | Weather and activities are placed in the context, so the model doesn't invent them. |
| **Human feedback incorporation** | Traveler feedback is fed to the agent, and a dedicated eval verifies it was honored. |

## Design Decisions

- **Evals as code.** Rules like "total is within budget" or "events exist in the activity data" are checked by plain functions. These are more dependable than asking the LLM whether it did well.
- **Same evals used twice.** They gate the initial plan and are also exposed as a tool, so the revision agent can check its own work.
- **ReAct for revision.** The agent can look up alternatives and recalculate costs, which a single prompt could not do. The tradeoff is more LLM calls and a more complex loop.
- **Calculator tool.** Arithmetic is delegated to code because LLM arithmetic is unreliable.
- **Pydantic everywhere.** Typed models catch malformed output early.
- **Staying within budget takes priority over extra activities** in the planning prompt, so conflicts are resolved by an explicit rule.

## Testing and Evaluation

Quality is checked by the evaluation functions in the notebook. Each is run on the initial plan and again on the revised plan:

| Evaluation | What it checks |
|---|---|
| `eval_start_end_dates_match` | The plan covers exactly the trip dates. |
| `eval_total_cost_is_accurate` | The stated total equals the sum of activity prices. |
| `eval_total_cost_is_within_budget` | The total doesn't exceed the budget. |
| `eval_itinerary_events_match_actual_events` | Every activity exists in the activity data. |
| `eval_itinerary_satisfies_interests` | The plan matches traveler interests. |
| `eval_activities_and_weather_are_compatible` | No weather-incompatible activities are scheduled. |
| `eval_traveler_feedback_is_incorporated` | The revised plan honors the traveler's feedback. |

In the saved notebook run, the initial and revised plans both finished with `success=True` and no failures. It was one run of one trip, so this is not a broad benchmark.

## Where Else This Pattern Can Be Used

The "generate, evaluate with rules, revise with tools" pattern applies to any plan with hard constraints:

- Meal and nutrition planning (calories, allergies, budget)
- Employee shift scheduling and staffing
- Study or training plans with time constraints
- Event and conference agenda planning
- Delivery and route planning
- Project schedules and resource allocation
- Financial planning with constraint checks

## Limitations and Future Improvements

Current limitations:
- Weather and activities come from mocked APIs for one fictional city and a few dates.
- Evaluations are limited to the rules written for this notebook.
- It plans from one set of preferences. There is no multi-party negotiation or conversation.
- No travel logistics (transport, lodging, opening hours, travel time).
- Runs in a notebook only.

Improvements for a real application:

1. **Real data sources:** live weather, events and venue APIs, and maps for travel time between activities.
2. **A conversational front end** that gathers preferences and feedback in chat, then builds `VacationInfo`.
3. **More constraints:** opening hours, travel time, accessibility, dietary needs, and group splitting when interests diverge.
4. **Soft-preference scoring** and several ranked alternative plans for the user to pick from.
5. **Booking and calendar integration**, and export to a shareable itinerary (PDF, calendar file).
6. **Cost and latency controls:** a smaller model for evals, caching, and a cap on revision iterations.
7. **Automated test suite** with varied trips and edge cases (all-rain days, tiny budgets).
8. **Web app** (FastAPI plus a front end) with saved trips.

## Project Structure

```
react-trip-itinerary-planner/
├── README.md
├── LICENSE
├── .gitignore
├── requirements.txt
├── project_starter.ipynb    # the full project: models, agents, evals, tools, revision loop
└── project_lib.py           # helpers: ChatAgent, mocked weather/activity APIs, narration
```

## Learning Context

This project is part of my learning of **Agentic AI** through the **Udacity Agentic AI course**. It covers role-based prompting, chain-of-thought, ReAct, tool use, and evaluation-driven feedback loops. The starter notebook and helper library come from Udacity, and I implemented the prompts, models, evaluation functions, tools and agents.

## License

Released under the MIT License (see [LICENSE](LICENSE)). Built for educational purposes.