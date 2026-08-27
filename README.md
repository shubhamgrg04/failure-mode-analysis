## Problem Statement
We need a scalable system to analyze large volumes of computer-use agent rollouts, identify where and why failures occur, group similar failures into an evolving taxonomy of failure modes, and make the results easy for researchers to query across tasks, domains, agent versions, and time. The system must remain auditable, cost-efficient, fault-tolerant, and able to reprocess historical rollouts as analysis methods improve.

## Sytem Overview
The solution is an event-driven, fault-tolerant analysis pipeline with the following steps
```
Raw Rollouts
     ↓
Normalize Trajectories
     ↓
Localize + Explain Failures
     ↓
Generate Failure Signatures
     ↓
Deduplicate + Assign Failure Modes
     ↓
Novel Failure Detection
     ↓
Queryable Failure Intelligence
```

### Architecure Diagram 
![Architecture Diagram ](architecture.png)

### Trajectory Discovery
Two mechanisms working together to provide quick, reliable and scalable pipeline:

**Primary: S3 event notification**: whenever a new file which matches a specific path pattern like - `s3://rollouts/task_*/rollout_*/trajectory.json` is created (assuming that trajectory.json file is created as the last step of new trajectory getting ingested into s3), it does two things:

- check and create an entry in `rollouts_registry` table in postgres db it not already created (in case S3 event arrives multiple times)
- enqueue a message to the `preprocessing` queue
-  
**Secondary: periodic reconciliation** - A periodic job that scans objects created within a timeframe, but are either missing in rollouts_registry table, or have failed and can be retried again (retries < max_retries).

Following is the schema for `rollout_registry` table.

```
Rollout Registry Table

rollout_id       run_123
task_id          task_456
agent_version    agent_v78
trajectory_uri   s3://...
status           DISCOVERED
analysis_version v4
created_at       ...


unique(rollout_id, analysis_version)
```

### Preprocessing

- Read `preprocessing` queue for new messages (rollouts) -> Check if the message needs processing by verifying status in `rollout_registry` table. This makes the step idempotent, which is critical for queues using atleast one delivery semantics.
- Once a rollout is qualified for further processing, following steps are taken:
  - Validate JSON, metadata, verify screenshot exists
  - Convert the trajectory into a normalised format usable by downstream services. This normalised format needs to be calculated once and can then be used by different analysis methods.
  - The normalised format is then stored as ``s3://rollouts/task_*/rollout_*/normalised_trajectory.json` in S3 for future processing.


A sample normalised trajectory would look something like this:

```json
{
  "rollout_id": "run_123",
  "steps": [
    {
      "step_id": 17,
      "timestamp": "...",
      "action": {
        "type": "click",
        "target": "Submit"
      },
      "screenshot": "s3://.../17.png"
    },
    {
      "step_id": 18,
      "action": {
        "type": "click",
        "target": "Submit"
      },
      "screenshot": "s3://.../18.png"
    }
  ],
  "outcome": {
    "status": "failure",
    "reason": "timeout"
  },
  ....
}
```

### Failure Localisation and representation

For this step, I would try to avoid sending huge amounts of data to a LLM/VLM to optimise cost and reduce model hallucination. Following is the approach I have in mind:

```
Failed Trajectory
       │
       ▼
Find Similar Successful Rollouts
       │
       ▼
Align Successful vs Failed Paths
       │
       ▼
Find Significant Divergence
       │
       ▼
Determine Agent vs Environment Failure
       │
       ▼
LLM/VLM verifies the candidate window
       │
       ▼
Failure Step + Root Cause + Evidence
```

#### 1. Find successful reference rollouts
For a failed rollout, retrieve K successful rollouts of the same task

#### 2. Align failed and successful trajectories
Different trajectories for the same task may take different numbers of steps.
We can use sequence alignment based on multiple factors like:
- UI/state similarity
- action similarity
- resulting state

For example:
```
SUCCESS                     FAILED

Open customer        ↔      Open customer
Create ticket        ↔      Create ticket
Fill form            ↔      Fill form
Select priority      ↔      Click wrong tab  ← divergence
Submit                      Go back
                            Submit
```

#### 3. Analyse meaning divergences between successful and failed trajectories using LLM/VLM
```
Task

Successful reference:
steps 26–30

Failed rollout:
steps 24–30

Candidate divergence:
step 27

Screenshots + actions + environment responses
```


#### In case there are no existing succesful trajectories for the task, the radius for analysis would increase and each step of the trajectory would be analysed as follows:
- At each step, estimate whether the resulting state moved the agent closer to the task goal using a LLM/VLM. The important event is a step where progress stops, regresses, or the agent moves into a state inconsistent with the goal.

Example:
```
Task: Create a support ticket

Step 8  ticket form opened          → progress
Step 9  customer selected           → progress
Step 10 priority selected           → progress
Step 11 navigates back to dashboard → regression
Step 12 searches unrelated page     → regression

Candidate failure origin = Step 11
```

Once a step is shortlisted for further analysis, call VLM/LLM with more indepth context to output failure in a structure format


In both the cases, the output will be converted to a structured format:

```json
{
  "failure_detected": true,
  "failure_step": 17,

  "failure_type": "action_failure",

  "cause": "Submit was clicked while a required field was invalid",

  "evidence": [
    {
      "step": 17,
      "type": "screenshot",
      "observation": "validation error visible"
    },
    {
      "step": 17,
      "type": "trajectory",
      "observation": "agent did not correct required field"
    }
  ],

  "confidence": 0.91
}
```

### Failure-Mode  Taxonomy Representation

```
1. Generate structured failure signature.

2. Generate embedding.

3. Search existing canonical failure patterns.

4. If a very close candidate exists:
      run semantic/causal duplicate verification.

      If true duplicate:
          attach failure to that pattern.
          inherit its failure-mode assignment.
          STOP.

5. Otherwise retrieve top-K existing failure modes
   using embedding similarity.

6. For each candidate mode:
      compare:
        - mode definition
        - causal attributes
        - inclusion/exclusion rules
        - representative examples
        - evidence from current failure

7. If confidence is sufficiently high:
      assign failure mode.

8. Otherwise:
      mark failure as UNASSIGNED (with a novelty score)

```
The critical steps here would be the generation of effective failure signature for better similarity match.

```
mechanism: perception_error
trigger: validation_error
agent_belief: form_complete
action: submit
environment_response: required_field_missing
recovery: repeated_same_action
root_cause: missed_required_field
```

Also, the distinction between marking a failure as duplicate failure vs belonging to same failure mode is critical. For example:

```
Failure A:
Agent failed to notice ZIP-code validation error
and repeatedly clicked Submit.

Failure B:
Agent failed to notice phone-number validation error
and repeatedly clicked Submit.
```

Both of these failures have high similarity but must not be treated as duplicates, rather classified as  instances of the same canonical failure pattern. To make this distinction effective, a heuristic approach can be used.

Also, to improve the quality of matching, each failure mode with be defined alongwith description of explicit indicators and exclusions:

```
FM-17 — Failure to recover from UI error

Definition:
Agent encounters evidence that an attempted action
failed but does not take an appropriate corrective action.

Typical indicators:
- error displayed
- same action repeated
- corrective action available

Exclusions:
- agent attempts valid recovery but environment fails
- unrecoverable application crash
- failure occurs before error is observable
```

For the unassigned failures, they will be given a novelty score so that researchers could easily find high novelty failures. One way to assign this score is to find how far the failure is from nearest existing failure modes. For example:

```

Novely Score  = 1 - 0.44 = 0.56
M17  Recovery failure       0.44
M31  Perception failure     0.39
M42  Wrong action           0.35


Novely Score  = 1 - 0.91 = 0.09
M17  Recovery failure       0.91
M31  Perception failure     0.63
M42  Wrong action           0.52

```

### Taxonomy Evolution

Periodic batch job which runs weekly or monthly. The goal is not just discovering new modes; it's also detecting when the existing taxonomy has become redundant or too coarse. The job dispatches 3 different jobs in turn,

- Find candidates for new failure mode 
- Find existing failure modes which can be merged
- Find existing failure modes that have grown quite large and have become too coarse
- Find existing failure modes that should be deprecated



Each of these jobs will do very specific thing and will differ in methodology:

#### 1. Find candidates for new faliure mode
- Cluster UNASSIGNED failures using algorithms like HDCSCAN which do not need a fixed number of expected cluster count
- Calculate Silhouette Score for finalising if the cluster is a good candidate for new failure mode


#### 2. Find existing failure modes which can be merged
- For each of the existing failure modes, calculate silhouette score. (use existing or recalculate the score if new failures are added to a failure mode)
- If score is below the threshold, then propose a merge for the failure modes.

#### 3. Find existing failure modes that have grown quite large and have become too coarse
- Check the largest failure modes (candidate failure count > threshold)
- Calculate cluster dispersion for these failure modes

$$
Dispersion(m)=N1​i∑​(1−cos(xi​,μm​))
$$

- For clusters which have dispersion > threshold, run HDBSCAN for all the candidates and then calculate Silhouette score to find if there are good candidates for splitting

#### 4. Find existing failure modes that should be deprecated

- Find modes where the latest candidate addition was long back or the failure mode is very rarely observed


Once all of these jobs finish, the next job generates a unified change set for human review like the following:

```
Taxonomy v5

Proposed changes:

+ CREATE FM72 "State loss after navigation"

↔ MERGE
  FM17 + FM31 → M73

✂ SPLIT
  FM10 → FM74 + FM75

− DEPRECATE FM7
```

There might be collisions in the unified change set since each the 4 sub plans were generated independently. For example:
```
Current taxonomy
FM10
FM20
FM30


Periodic analysis independently proposes:
P1: SPLIT FM10 → FM11 + FM12
P2: MERGE FM10 + FM20 → FM40
P3: MERGE FM20 + FM30 → FM50
```

P1 and P2 collide because they both mutate FM10. P2 and P3 collide because they both consume FM20. 

Cases like these can be handled with human intervention. I have not deep-dived into such cases, but a human + algorithm middle ground can be figured out for this.


### Storage and retrieval

For the data storage part, I would limit the data stores to minimum as to avoid infra overhead of maintaining each one. The 5 layers I would absolutely need are:

- S3 - Raw trajectory JSON, normalized trajectories, screenshots, logs
- Postgres - Source of truth for tasks, rollouts, failures, taxonomy, assignments
- pgvector - Failure signatures, Failure Mode embeddings
- Kafka - as message broker


```sql
tasks
-----
task_id              PK
task_name
task_type
domain
task_definition_uri
created_at
```

```sql
rollouts
--------
rollout_id                PK
task_id                   FK
agent_version
environment_version
outcome                   -- SUCCESS / FAILURE
raw_trajectory_uri
normalized_trajectory_uri
started_at
completed_at
```

```sql
failures
--------
failure_id                 PK
rollout_id                 FK
failure_start_step
failure_end_step
failure_type
mechanism
root_cause
failure_summary
failure_signature_json
confidence
novelty_score
analysis_version
created_at
```

```sql
failure_evidence
----------------
evidence_id                PK
failure_id                 FK
step_id
evidence_type              -- SCREENSHOT / ACTION / LOG / RESPONSE
artifact_uri
observation
confidence
```


```sql
failure_modes
-------------
failure_mode_id             PK
name
definition
parent_mode_id              FK nullable -- TO ENABLE MERGING AND SPLITTING
indicators_json
exclusions_json
embedding                   VECTOR
status                      -- ACTIVE / DEPRECATED
created_at
```

```sql
failure_mode_assignments
------------------------
assignment_id               PK
failure_id                  FK
failure_mode_id             FK
taxonomy_version_id         FK
analysis_version
created_at
```

```sql
taxonomy_versions
-----------------
taxonomy_version_id         PK
version_number
status                      -- DRAFT / ACTIVE / RETIRED
created_at
approved_at
```

### Scalability

Following are the bottlenecks I think this will face as the scale increases.

| Bottleneck                                    | Today: tens of thousands                         | At much larger scale                                                                                                                                       |
| --------------------------------------------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------        |
| **LLM/VLM failure analysis**                  | Biggest cost + latency bottleneck                | Improve deterministic filtering further to analyze only candidate windows, perform batch requests, improve caching, route easy cases to cheaper models     |
| **Trajectory preprocessing**                  | Horizontal workers behind Kafka are sufficient   | Partition Kafka by `task_id/rollout_id`, autoscale stateless workers                                                                                       |
| **Postgres writes**                           | Fine at current scale                            | Improve indexes, partition large tables by time/version; move analytical scans away to Snowflake                                                           |
| **pgvector similarity search**                | Fine for tens/hundreds of thousands of failures  | Move to a dedicated vector store                                                                                                                           |
| **Researcher aggregate queries**              | Postgres is sufficient initially                 | Add Snowflake with denormalised data suited for high frequency researcher queries                                                                          |
| **Taxonomy clustering**                       | Weekly HDBSCAN over unassigned failures is cheap | Cluster incrementally; only recluster new/unassigned failures and high-dispersion modes instead of the entire history                               |
| **Reprocessing after model/taxonomy changes** | Straightforward                                  | Version every artifact and reprocess only affected failures instead of all                                             |
| **Kafka backlog / worker failures**           | Retries + idempotency sufficient                 | Separate queues/topics by stage, DLQs, consumer autoscaling based on lag, backpressure for downstream LLM APIs                                      |



### Key Design Choices
- Immutable raw layer: never rewrite raw trajectories.
- Reuse already processed steps unless required to be reprocessed 
- Each step in the pipeline should be independently scalable
- Try deterministic failure analysis first, before using LLM/VLM analysis
- Taxonomy should be versioned to keep it consistent even after updates
- Query layer should be flexible enough to support slicing by task, domain, agent/model version, failure mode, and time, while allowing every aggregate to drill back to individual rollouts.

