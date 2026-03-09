# Pizza Ordering Chatbot

A small, single-file Python chatbot that simulates placing a pizza order via the command line. This README documents what the project does, how to run it, and quick notes for extending it.

## Features

- Command-line interactive ordering flow
- Collects pizza size, toppings, quantity, and delivery/pickup option
- Simple validation and order summary output
 - Demonstrates boolean operators and expressions
 - Uses `if`, `elif`, and `else` branching for input handling
 - Contains a loop to collect repeated input (e.g., multiple toppings or multiple orders)
 - Provides a foundation for becoming familiar with Python libraries and expanding the codebase

## Requirements

- Python 3.8+

## Running

From the project root, run:

```bash
python pizza_ordering_chatbot.py
```

The script will prompt you for order details and print a summary when complete.

## Example

A typical session might look like:

- Choose a pizza size (small/medium/large)
- Enter one or more toppings separated by commas
- Enter quantity
- Choose delivery or pickup
- See final order summary and total

## Extending

- Add pricing and cost calculation
- Persist orders to a file or database
- Replace CLI with a GUI or web interface
- Add input sanitization and richer validation
 - Introduce third-party libraries (e.g., `click`, `typer`, `pydantic`) to learn common tooling
 - Refactor branching and looping into functions for clearer control flow and testing

## Files

- `pizza_ordering_chatbot.py` — main chatbot script

## License

Use however you like; add a license file if you need formal terms.
