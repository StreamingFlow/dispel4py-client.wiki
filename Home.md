# Usuar Manual

## CLI Options (laminar.py)

This section provides a comprehensive overview of the Command Line Interface (CLI) options available in the laminar.py script. These commands allow users to interact with the Laminar framework to manage and execute workflows and Processing Elements (PEs).

First you should to register: `python register.py`. Then you should start the cli: `python laminar.py`. This will ask you the username and password that you used in the registration steps

CLI Commands
* help: Displays the available commands and their usage.
* register_pe <pe_file>: Registers a new Processing Element (PE) using the specified PE file
* register_workflow <workflow_file>: Registers a new workflow from the specified file
* get_pe <pe_name_or_id>: Retrieves details about a specific PE by name or ID.
* get_workflow <workflow_name_or_id>: Retrieves details about a specific workflow by name or ID.
* describe <pe_or_workflow_name_or_id>: Provides a detailed description of a specific PE or workflow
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
print(response)```

* Getting Details of a PE:

```python
Copy code
from client import get_pe

pe_details = get_pe('example_pe')
print(pe_details)```

* Getting Details of a Workflow:

```
from client import get_workflow

workflow_details = get_workflow('example_workflow')
print(workflow_details)```

* Performing a Semantic Search:
```
from client import search_registry_semantic

results = search_registry_semantic("anomaly detection")
for result in results:
    print(result)```

* Running a Workflow:

```from client import run_workflow

run_response = run_workflow('example_workflow', execution_mode='multiprocess')
print(run_response)```

### Examples

* Example 1: Registering and Searching for a PE
```
from client import register_pe, search_registry_literal

# Register a PE
register_pe('IsPrime.py')

# Search for the PE
search_results = search_registry_literal('prime')
print(search_results)```

* Example 2: Running a Workflow

```from client import register_workflow, run_workflow

# Register a workflow
register_workflow('AstroPhysics.py')

# Run the workflow in parallel mode
run_workflow('AstroPhysics', execution_mode='multiprocess')```




