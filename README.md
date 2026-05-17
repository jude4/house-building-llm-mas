# MAS Lab 10 - House Building LLM Agents

This lab simulates a multi-agent house-building negotiation.

The environment has one house owner agent, `ACME`, and several company agents.
For each construction item, the game runs in two stages:

1. Auction stage: ACME announces a budget for the item. Companies whose costs are covered decide whether to bid.
2. Negotiation stage: ACME negotiates with the selected companies using monotonic concession. ACME's offers must increase, while company counter-offers must decrease.

The assignment completion point is the behavior of `MyACMEAgent` and `MyCompanyAgent` in [agents/student_agent.py](agents/student_agent.py). In this version, the Python code already stores the needed state and delegates decisions to the prompt files in [prompts/](prompts/).

## Files to Know

- [environment.py](environment.py): runs the auction and negotiation phases.
- [communication.py](communication.py): defines negotiation messages and checks the monotonic concession protocol.
- [agents/student_agent.py](agents/student_agent.py): implements the required student agents and passes state into the LLM prompts.
- [prompts/acme_propose_item_budget.txt](prompts/acme_propose_item_budget.txt): ACME auction pricing strategy.
- [prompts/acme_provide_negotiation_offer.txt](prompts/acme_provide_negotiation_offer.txt): ACME negotiation offer strategy.
- [prompts/company_decide_bid.txt](prompts/company_decide_bid.txt): company auction bid strategy.
- [prompts/company_respond_to_offer.txt](prompts/company_respond_to_offer.txt): company negotiation counter-offer strategy.

## Running

Install Python 3, then install dependencies:

```powershell
pip install -r requirements.txt
```

Copy [.env.example](.env.example) to `.env` and set `OPENAI_API_KEY`.

Run the simulation:

```powershell
python environment.py
```

The default run uses [config-ACME-project.cfg](config-ACME-project.cfg), [config-companies-2.cfg](config-companies-2.cfg), and [game.cfg](game.cfg).

## Expected Strategy

The prompts are designed so that:

- ACME starts auction prices below the maximum budget, then increases across rounds.
- Companies only bid when the announced budget covers their item cost.
- ACME increases offers during negotiation.
- Companies lower counter-offers during negotiation while staying above cost.
- Agreement is reached when ACME's offer meets or exceeds a company's counter-offer.
