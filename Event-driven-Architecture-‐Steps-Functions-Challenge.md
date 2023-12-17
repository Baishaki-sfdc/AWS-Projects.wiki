challenge goal: Process only orders from locations in the EU (eu-west or eu-east) using a AWS Step Functions target (OrderProcessing). In this use case, we are demonstrating how a Step Function execution can be triggered to process orders as they are published by the Orders bus.
Step 1: Implement an EventBridge rule to target Step Functions
Use the EventBridge Console to:
1. Add a rule to the Orders event bus with the name EUOrdersRule
2. Define an event pattern to match events with a detail location in eu-west or eu-east
3. Target the Order Processing Step Functions state machine
Here is a sample event to reference when writing the event pattern: