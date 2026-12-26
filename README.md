# Oracle SCM Inventory Replenishment Agent

This Python demo uses two CrewAI agents to review a stock record and simulate a replenishment request. An analyst checks demand and stock levels. A second agent drafts a request if the analyst recommends replenishment. The script uses five sample items in a pandas table and sends no purchase orders to Oracle.

## Project diagrams

| Stock on hand | Reorder point | Suggested units |
| --- | --- | --- |
| ![Laptop 12, Printer 8, Monitor 5](stock-on-hand.svg) | ![Laptop 15, Printer 10, Monitor 8](reorder-point.svg) | ![Laptop 18, Printer 18, Monitor 17](suggested-units.svg) |

The charts show three items below their reorder points. Each bar uses the same 0–20 unit scale. Values come from the sample inventory and the Python calculation in [inventory_replenishment_agent.py](inventory_replenishment_agent.py).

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
