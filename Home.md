# Usuar Manual

## Installation Steps

 * First install the **client** following the [the client instructions](https://github.com/StreamingFlow/dispel4py-client?tab=readme-ov-file#laminar-client-instructions)

 * Then install the **sever** (if using the same computing environment (e.g. laptop) in another terminal tab), using the [sever instructions](https://github.com/StreamingFlow/dispel4py-server?tab=readme-ov-file#laminar-server-installation-and-execution). We recommend to install it using the [dockerize option](https://github.com/StreamingFlow/dispel4py-server?tab=readme-ov-file#docker-execution).

 * Finally install the **execution-engine** (if using the same computing environment (e.g. laptop) in another terminal tab), using the [execution engine](https://github.com/StreamingFlow/dispel4py-execution?tab=readme-ov-file#laminar-execution-instructions). We recommend to install it using the [dockerize option](https://github.com/StreamingFlow/dispel4py-execution?tab=readme-ov-file#docker).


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
* register_pe <pe_file>: Registers a new Processing Element (PE) using the specified PE file. If any of the PEs are already registered, the command won't register them again. 
```
(laminar) register_pe isprimePE.py
• IsPrime - IsPrime (ID 199)
• NumberProducer - NumberProducer (ID 200)
• PrintPrime - PrintPrime (ID 201)

```
* register_workflow <workflow_file>: Registers a new workflow from the specified file. If the workflow or any of its PEs are already registered, the command won't register them again. 
```
(laminar) register_workflow wordcount_wf.py
Found PEs
• CountWords - type (ID 189)
• SplitLines - type (ID 190)
• SplitWords - type (ID 191)
Found workflows
• wordcount_wf - WorkflowGraph (ID 192)
```
* describe <pe_or_workflow_name_or_id> <--source code>: Provides a detailed description of a specific PE or workflow. If flag --source_code or -sc, is provided, the source code of the workflow or PE will be printed. 
```
(laminar) help describe
It provides the information on PEs or workflow by its name
Usage: describe [identifier] [--source_code | -sc]

(laminar) describe 189 -sc
PE name: CountWords
inputconnections: {'input': {'name': 'input', 'grouping': [0]}} 
outputconnections: {'output': {'name': 'output'}} 
numprocesses: 1 
count: defaultdict(<class 'int'>, {}) 

PE Source Code:

class CountWords(GenericPE):
    def __init__(self):
        
        from collections import defaultdict
        GenericPE.__init__(self)
        self._add_input("input", grouping=[0])
        self._add_output("output")
        self.count=defaultdict(int)
        
    def _process(self, inputs):
        import os 
        word, count = inputs['input']
        self.count[word] += count
    
    def _postprocess(self):
        print(self.count)
        self.write('output', self.count)
```
* remove_pe <pe_name_or_id>: Removes a PE from the registry.
```
(laminar) remove_pe 190
```

* remove_workflow <workflow_name_or_id>: Removes a workflow from the registry.
```
(laminar) remove_workflow 188
```
* remove_all: Removes all PEs and workflows from the registry.
```
(laminar) remove_all
```
* literal_search <search_term>: Performs a literal search in the registry.
```
(laminar) help literal_search
Searches the registry for workflows and processing elements matching the search term in the name or description.

Arguments:
  search_type   Type of items to search for. Choices are:
                - 'workflow': Search only for workflows
                - 'pe': Search only for processing elements (PEs)
                - 'both': Search for both workflows and PEs (default)
  search_term   The term to search for in the registry.

Usage:
  literal_search [workflow|pe|both] [string]

Examples:
  literal_search workflow some_term
  literal_search pe some_term
  literal_search both some_term

(laminar) literal_search both "words" 

REGISTRY

Result 1: ID: 189
PE Name: CountWords
Description: CountWords - Count the number of words in the sequence.

Result 2: ID: 191
PE Name: SplitWords
Description: SplitWords class.

Result 3: ID: 199
PE Name: IsPrime
Description: A pe to check if the PE has a sequence of words.

Result 4: ID: 192
Workflow Name: wordcount_wf
Description: This function is a utility function to add a count of words in the input file.

[<module_name_1723495120_0.CountWords object at 0x331c16230>, <module_name_1723495120_0.SplitWords object at 0x331c16770>, <module_name_1723495326_3.IsPrime object at 0x331c15c30>, <dispel4py.workflow_graph.WorkflowGraph object at 0x331c14790>]
```

* search_semantic <search_term>: Performs a semantic search in the registry
```
(laminar) help semantic_search
Searches the registry for workflows and processing elements matching semantically the search term.

Arguments:
  search_type   Type of items to search for. Choices are:
                - 'workflow': Search only for workflows
                - 'pe': Search only for processing elements (PEs)
  search_term   The term to search for in the registry.

Usage:
  semantic_search [workflow|pe] [search_term] 

Examples:
  semantic_search workflow some_term 
  semantic_search pe some_term 

(laminar) semantic_search pe "a pe that detects anomalies"
Performing similarity search on pe, with query type: text
Encoding query as text...
   peId              peName                                        description  cosine_similarity
5   195  AnomalyDetectionPE                              Anomaly detection PE.           0.755419
7   199             IsPrime   A pe to check if the PE has a sequence of words.           0.419483
4   194          AlertingPE                                  AlertingPE class.           0.388923
3   193     AggregateDataPE  AggregateDataPE - Aggregate data from a sequen...           0.221354
6   196     NormalizeDataPE  This pe normalizes the temperature of a record...           0.214477
[<module_name_1723495129_1.AnomalyDetectionPE object at 0x3309f41f0>, <module_name_1723495326_3.IsPrime object at 0x3309f5690>, <module_name_1723495129_1.AlertingPE object at 0x3309f7d60>, <module_name_1723495129_1.AggregateDataPE object at 0x3309f4520>, <module_name_1723495129_1.NormalizeDataPE object at 0x3309f4ca0>]

(laminar) describe 195 --source_code
PE name: AnomalyDetectionPE
inputconnections: {'input': {'name': 'input'}} 
outputconnections: {'output': {'name': 'output'}} 
numprocesses: 1 
threshold: 0.1 
temperatures: [] 

PE Source Code:

class AnomalyDetectionPE(IterativePE):
    def __init__(self, threshold=0.1):
        IterativePE.__init__(self)
        self.threshold = threshold
        self.temperatures = []

    def _process(self, data):
        temp = data['normalized_temperature']
        self.temperatures.append(temp)
        mean_temp = np.mean(self.temperatures)
        if abs(temp - mean_temp) > self.threshold:
            data['anomaly'] = True
        else:
            data['anomaly'] = False
        return data
```

* code_recommendation <code_snippet>: Recommends code snippets based on the provided code snippet.

```
(laminar) help code_recommendation
Provides code recommdations from registered workflows and processing elements matching the code snippet.

Arguments:
  search_type   Type of items to search for. Choices are:
                - 'workflow': Search only for workflows
                - 'pe': Search only for processing elements (PEs)
  code_snippet   The code_snippet to get recommendations from the registry.

Options:
  --embedding_type  The type of embedding to use. Choices are:
                - 'spt': Perform a search based on SPT features
                - 'llm': Perform a search based on LLM-generated embeddings

Note: code recommdations for workflows only possible with 'spt' embedding_type 

Usage:
  semantic_search [workflow|pe] [code_snippet] [--embedding_type llm|spt]

Examples:
  code_recommendation pe code_snippet --embedding_type spt
  code_recommendation workfkow code_snippet --embedding_type spt
  code_recommendation pe code_snippett --embedding_type llm

(laminar) code_recommendation pe "if abs(temp - mean_temp) > self.threshold:" 
line 1:42 mismatched input '<EOF>' expecting INDENT
Pruning 2 [1, 2]

   peId              peName                                        description  score                          simlarFunc
0   195  AnomalyDetectionPE                              Anomaly detection PE.    9.0           def _process(self, data):
3   195  AnomalyDetectionPE                              Anomaly detection PE.    8.0  def __init__(self, threshold=0.1):
1   189          CountWords  CountWords - Count the number of words in the ...    5.0                 def __init__(self):
2   194          AlertingPE                                  AlertingPE class.    5.0           def _process(self, data):
[<module_name_1723495129_1.AnomalyDetectionPE object at 0x331c718a0>, <module_name_1723495129_1.AnomalyDetectionPE object at 0x331c733d0>, <module_name_1723495120_0.CountWords object at 0x331c73580>, <module_name_1723495129_1.AlertingPE object at 0x331c717e0>]
```
* run_workflow <workflow_name_or_id> <execution_mode>: Executes a workflow in the specified mode (sequential, multiprocess, redis).
bash
```
(laminar) help run

        Runs a workflow in the registry based on the provided name or ID.

        Usage:
            run identifier [options]

        Options:
            identifier               Name or ID of the workflow to run
            --rawinput               Treat input as a raw string instead of evaluating it
            -v, --verbose            Enable verbose output
            -i, --input <data>       Input data for the workflow
            -r, --resource <resource> Specify resources required by the workflow (can be used multiple times)
            --multi                  Run the workflow in parallel using multiprocessing
            --dynamic                Run the workflow in parallel using Redis

        Examples:
            run my_workflow -i '[{"input" : "1,2,3"}]' 
            run my_workflow -i 100 --dynamic -v
            run 123 --input "[{"input" : "1,2,3"}]" --multi --verbose
            run my_workflow --dynamic --resource file1.txt --resource file2.txt
        
(laminar) run 192 -i '[{"input" : "hello hello hello this this is an example example of word word word word count count"}]' 
{'CountWords5': {'output': [{'hello': 3, 'this': 2, 'is': 1, 'an': 1, 'example': 2, 'of': 1, 'word': 4, 'count': 2}]}}

(laminar) run 198 -i '[{"input" : "sensor_data_1000.json"}]' --resource sensor_data_1000.json --multi -v
Requested resources: ['sensor_data_1000.json']
File response: 200 
{'read': [{'input': 'sensor_data_1000.json'}]}
Processes: {'read6': range(0, 1), 'NormalizeDataPE7': range(1, 3), 'AnomalyDetectionPE8': range(3, 5), 'AlertingPE9': range(5, 7), 'AggregateDataPE10': range(7, 9)}
read6 (rank 0): Processed 1 iteration.
Anomaly detected at 2024-03-22T10:39:00.000: Temperature=29.8743859458, Normalized Temp is 0.746859648645
Anomaly detected at 2024-03-22T12:47:00.000: Temperature=15.8899814834, Normalized Temp is 0.397249537085
Anomaly detected at 2024-03-22T13:03:00.000: Temperature=30.9257854706, Normalized Temp is 0.773144636765
Anomaly detected at 2024-03-22T14:23:00.000: Temperature=15.7627896467, Normalized Temp is 0.3940697411675
Anomaly detected at 2024-03-22T14:55:00.000: Temperature=16.0835392612, Normalized Temp is 0.40208848153
Anomaly detected at 2024-03-22T15:27:00.000: Temperature=13.8187058455, Normalized Temp is 0.34546764613750003
Anomaly detected at 2024-03-22T10:52:00.000: Temperature=25.388832432, Normalized Temp is 0.6347208108
NormalizeDataPE7 (rank 2): Processed 500 iterations.
......
AlertingPE9 (rank 6): Processed 500 iterations.
Average temperature of last 5 readings: 26.24122373222
Average temperature of last 5 readings: 25.25861689112
AggregateDataPE10 (rank 7): Processed 500 iterations.
AggregateDataPE10 (rank 8): Processed 500 iterations.
```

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




