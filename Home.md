# Usuar Manual

## CLI Options (laminar.py)

This section provides a comprehensive overview of the Command Line Interface (CLI) options available in the laminar.py script. These commands allow users to interact with the Laminar framework to manage and execute workflows and Processing Elements (PEs).

First you should to register: `python register.py`. Then you should start the cli: `python laminar.py`. This will ask you the username and password that you used in the registration steps

CLI Commands
* help: Displays the available commands and their usage.
```
(laminar) help

Documented commands (type help <topic>):
========================================
code_recommendation  quit               remove_workflow            
describe             register_pe        run                        
help                 register_workflow  semantic_search            
list                 remove_all         update_pe_description      
literal_search       remove_pe          update_workflow_description
```
* list: List all the PEs and Workflows of the registry. 
```
(laminar) list

REGISTRY

Result 1: ID: 185
PE Name: IsPrime
Description: A pe to check if the PE has a sequence of words.

Result 2: ID: 186
PE Name: NumberProducer
Description: The number producer class.

Result 3: ID: 187
PE Name: PrintPrime
Description: Print the number of words in the sequence of unique tokens in the sequence of words in the

Result 4: ID: 189
PE Name: CountWords
Description: CountWords - Count the number of words in the sequence.

Result 5: ID: 190
PE Name: SplitLines
Description: SplitLines class.

Result 6: ID: 191
PE Name: SplitWords
Description: SplitWords class.

Result 7: ID: 193
PE Name: AggregateDataPE
Description: AggregateDataPE - Aggregate data from a sequence of readings.

Result 8: ID: 194
PE Name: AlertingPE
Description: AlertingPE class.

Result 9: ID: 195
PE Name: AnomalyDetectionPE
Description: Anomaly detection PE.

Result 10: ID: 196
PE Name: NormalizeDataPE
Description: This pe normalizes the temperature of a record in a PE object.

Result 11: ID: 197
PE Name: ReadSensorDataPE
Description: This pe reads the data from a JSON file and writes it to the output file.

Result 12: ID: 188
Workflow Name: isprime_wf
Description: check if the num is prime or not

Result 13: ID: 192
Workflow Name: wordcount_wf
Description: This function is a utility function to add a count of words in the input file.

Result 14: ID: 198
Workflow Name: sensorWorkflow
Description: This function is called to read the data from a file in the current directory and write the

<module_name_1723494432_0.IsPrime object at 0x331bb4e50>
<module_name_1723494432_0.NumberProducer object at 0x331abcb20>
<module_name_1723494432_0.PrintPrime object at 0x331bc1990>
<module_name_1723495120_0.CountWords object at 0x331c30490>
<module_name_1723495120_0.SplitLines object at 0x331c30e50>
<module_name_1723495120_0.SplitWords object at 0x331c30700>
<module_name_1723495129_1.AggregateDataPE object at 0x3309e5f90>
<module_name_1723495129_1.AlertingPE object at 0x3309e7eb0>
<module_name_1723495129_1.AnomalyDetectionPE object at 0x3309e7a30>
<module_name_1723495129_1.NormalizeDataPE object at 0x331aa5630>
<module_name_1723495129_1.ReadSensorDataPE object at 0x331aa7c70>
<dispel4py.workflow_graph.WorkflowGraph object at 0x3309b8b80>
<dispel4py.workflow_graph.WorkflowGraph object at 0x3309d6cb0>
<dispel4py.workflow_graph.WorkflowGraph object at 0x331c64a90>
```
* register_pe <pe_file>: Registers a new Processing Element (PE) using the specified PE file
* register_workflow <workflow_file>: Registers a new workflow from the specified file
* get_pe <pe_name_or_id>: Retrieves details about a specific PE by name or ID.
* get_workflow <workflow_name_or_id>: Retrieves details about a specific workflow by name or ID.
* describe <pe_or_workflow_name_or_id> <--source code>: Provides a detailed description of a specific PE or workflow. If flag --source_code or -sc, is provided, the source code of the workflow or PE will be printed. 
* remove_pe <pe_name_or_id>: Removes a PE from the registry.
* remove_workflow <workflow_name_or_id>: Removes a workflow from the registry.
* remove_all: Removes all PEs and workflows from the registry.
* search_literal <search_term>: Performs a literal search in the registry.
* search_semantic <search_term>: Performs a semantic search in the registry
* code_recommendation <code_snippet>: Recommends code snippets based on the provided code snippet.
* run_workflow <workflow_name_or_id> <execution_mode>: Executes a workflow in the specified mode (sequential, multiprocess, redis).
bash

## Using Client Functions in Notebooks and Scripts (client.py)

This section covers how to use the client functions provided by client.py directly in Python scripts or Jupyter notebooks. These functions provide more granular control over workflows and PEs.

### Basic Operations:

* Registering a PE:
```
from client import register_pe

response = register_pe('example_pe.py')
print(response)
```

* Registering a Workflow:

```
from client import register_workflow

response = register_workflow('example_workflow.py')
print(response)
```

* Getting Details of a PE:

```
from client import get_pe

pe_details = get_pe('example_pe')
print(pe_details)
```

* Getting Details of a Workflow:

```
from client import get_workflow

workflow_details = get_workflow('example_workflow')
print(workflow_details)
```

* Performing a Semantic Search:

```
from client import search_registry_semantic

results = search_registry_semantic("anomaly detection")
for result in results:
    print(result)
```

* Running a Workflow:

```
from client import run_workflow

run_response = run_workflow('example_workflow', execution_mode='multiprocess')
print(run_response)
```

### Examples

* Example 1: Registering and Searching for a PE
```
from client import register_pe, search_registry_literal

# Register a PE
register_pe('IsPrime.py')

# Search for the PE
search_results = search_registry_literal('prime')
print(search_results)
```

* Example 2: Running a Workflow

```
from client import register_workflow, run_workflow

# Register a workflow
register_workflow('AstroPhysics.py')

# Run the workflow in parallel mode
run_workflow('AstroPhysics', execution_mode='multiprocess')
```




