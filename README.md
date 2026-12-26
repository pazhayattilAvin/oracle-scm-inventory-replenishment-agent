# Oracle SCM Inventory Replenishment Agent

This Python demo uses two CrewAI agents to review a stock record and simulate a replenishment request. An analyst checks demand and stock levels. A second agent drafts a request if the analyst recommends replenishment. The script uses five sample items in a pandas table and sends no purchase orders to Oracle.

## Screenshots

These terminal screenshots show the three Python tool functions called directly for `ITEM001` without the CrewAI decorators or a model key. The final status is simulated. No request went to a purchasing system.

### Inventory lookup

![Inventory lookup](stock.jpg)

### Reorder quantity

![Reorder quantity](quantity.jpg)

### Simulated request

![Simulated request](request.jpg)

## Worked example

For `ITEM001`, the laptop has 12 units in stock and a reorder point of 15. Monthly demand is 25 units and delivery takes 7 days. The tool adds a fixed buffer of 10 units, drops the fractional part and returns at least zero.

```python
max(0, int((25 / 30) * 7 + 15 - 12 + 10))  # 18 units
```

The quantity is a suggestion. The agent separately decides whether to request it.

## Run the simulation

Use Python 3.11 with pandas and CrewAI. The file currently sets its model provider configuration inside the script. Before running it, replace the placeholder credential assignment with a local environment lookup and keep credentials out of version control.

```sh
python -m pip install pandas crewai
python inventory_replenishment_agent.py
```

Enter `ITEM001` when prompted and compare the result with the calculation above.
