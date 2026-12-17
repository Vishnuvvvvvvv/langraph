For now, I would simplify the architecture considerably.

You have **one chat screen, one active customer assessment, and one LangGraph execution context.**

The advisor starts chatting about a customer, provides information in natural language, answers the questions returned by your stored procedure, and eventually receives an underwriting assessment.

If the advisor clicks **Clear Chat**, the entire temporary assessment state is reset. The next conversation starts with a new customer.

You don't need customer management, multiple threads, customer lookup, or long-term memory at this stage.

My recommendation is to start with **9 main LangGraph nodes**, with conditional edges and a question retrieval loop.

# **1. Recommended LangGraph architecture**

Recommended: 9 main nodes

\#chatgpt-mermaid-\_r_l5\_{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;fill:rgb(13, 13, 13);}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#chatgpt-mermaid-\_r_l5\_ .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_l5\_ .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#chatgpt-mermaid-\_r_l5\_ .error-icon{fill:rgb(243, 243, 243);}#chatgpt-mermaid-\_r_l5\_ .error-text{fill:rgb(13, 13, 13);stroke:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_l5\_ .edge-thickness-normal{stroke-width:1px;}#chatgpt-mermaid-\_r_l5\_ .edge-thickness-thick{stroke-width:3.5px;}#chatgpt-mermaid-\_r_l5\_ .edge-pattern-solid{stroke-dasharray:0;}#chatgpt-mermaid-\_r_l5\_ .edge-thickness-invisible{stroke-width:0;fill:none;}#chatgpt-mermaid-\_r_l5\_ .edge-pattern-dashed{stroke-dasharray:3;}#chatgpt-mermaid-\_r_l5\_ .edge-pattern-dotted{stroke-dasharray:2;}#chatgpt-mermaid-\_r_l5\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_l5\_ .marker.cross{stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_l5\_ svg{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:16px;}#chatgpt-mermaid-\_r_l5\_ p{margin:0;}#chatgpt-mermaid-\_r_l5\_ .label{font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_l5\_ .cluster-label text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_l5\_ .cluster-label span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_l5\_ .cluster-label span p{background-color:transparent;}#chatgpt-mermaid-\_r_l5\_ .label text,#chatgpt-mermaid-\_r_l5\_ span{fill:rgb(13, 13, 13);color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_l5\_ .node rect,#chatgpt-mermaid-\_r_l5\_ .node circle,#chatgpt-mermaid-\_r_l5\_ .node ellipse,#chatgpt-mermaid-\_r_l5\_ .node polygon,#chatgpt-mermaid-\_r_l5\_ .node path{fill:rgb(222, 234, 251);stroke:rgb(83, 154, 248);stroke-width:1px;}#chatgpt-mermaid-\_r_l5\_ .rough-node .label text,#chatgpt-mermaid-\_r_l5\_ .node .label text,#chatgpt-mermaid-\_r_l5\_ .image-shape .label,#chatgpt-mermaid-\_r_l5\_ .icon-shape .label{text-anchor:middle;}#chatgpt-mermaid-\_r_l5\_ .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#chatgpt-mermaid-\_r_l5\_ .rough-node .label,#chatgpt-mermaid-\_r_l5\_ .node .label,#chatgpt-mermaid-\_r_l5\_ .image-shape .label,#chatgpt-mermaid-\_r_l5\_ .icon-shape .label{text-align:center;}#chatgpt-mermaid-\_r_l5\_ .node.clickable{cursor:pointer;}#chatgpt-mermaid-\_r_l5\_ .root .anchor path{fill:rgb(143, 143, 143)!important;stroke-width:0;stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_l5\_ .arrowheadPath{fill:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_l5\_ .edgePath .path{stroke:rgb(143, 143, 143);stroke-width:1px;}#chatgpt-mermaid-\_r_l5\_ .flowchart-link{stroke:rgb(143, 143, 143);fill:none;}#chatgpt-mermaid-\_r_l5\_ .edgeLabel{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_l5\_ .edgeLabel p{background-color:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_l5\_ .edgeLabel rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_l5\_ .labelBkg{background-color:rgba(252, 252, 252, 0.5);}#chatgpt-mermaid-\_r_l5\_ .cluster rect{fill:rgb(243, 243, 243);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_l5\_ .cluster text{fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_l5\_ .cluster span{color:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_l5\_ div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";font-size:12px;background:rgb(243, 243, 243);border:1px solid rgba(0, 0, 0, 0.1);border-radius:2px;pointer-events:none;z-index:100;}#chatgpt-mermaid-\_r_l5\_ .flowchartTitleText{text-anchor:middle;font-size:18px;fill:rgb(13, 13, 13);}#chatgpt-mermaid-\_r_l5\_ rect.text{fill:none;stroke-width:0;}#chatgpt-mermaid-\_r_l5\_ .icon-shape,#chatgpt-mermaid-\_r_l5\_ .image-shape{background-color:rgb(252, 252, 252);text-align:center;}#chatgpt-mermaid-\_r_l5\_ .icon-shape p,#chatgpt-mermaid-\_r_l5\_ .image-shape p{background-color:rgb(252, 252, 252);padding:2px;}#chatgpt-mermaid-\_r_l5\_ .icon-shape .label rect,#chatgpt-mermaid-\_r_l5\_ .image-shape .label rect{opacity:0.5;background-color:rgb(252, 252, 252);fill:rgb(252, 252, 252);}#chatgpt-mermaid-\_r_l5\_ .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#chatgpt-mermaid-\_r_l5\_ .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#chatgpt-mermaid-\_r_l5\_ .node .neo-node{stroke:rgb(83, 154, 248);}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].node rect,#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].cluster rect,#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].node polygon{stroke:url(#chatgpt-mermaid-\_r_l5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].swimlane.cluster rect{filter:none;}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].node path{stroke:url(#chatgpt-mermaid-\_r_l5\_-gradient);stroke-width:1px;}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].node .outer-path{filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].node .neo-line path{stroke:rgb(83, 154, 248);filter:none;}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].node circle{stroke:url(#chatgpt-mermaid-\_r_l5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].node circle .state-start{fill:#000000;}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].icon-shape .icon{fill:url(#chatgpt-mermaid-\_r_l5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_l5\_ [data-look="neo"].icon-shape .icon-neo path{stroke:url(#chatgpt-mermaid-\_r_l5\_-gradient);filter:drop-shadow( 1px 2px 2px rgba(185,185,185,1));}#chatgpt-mermaid-\_r_l5\_ .node text{font-size:14px;font-weight:600;letter-spacing:normal;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_l5\_ .edgeLabels text{font-size:13px;font-weight:600;letter-spacing:-0.08px;fill:rgb(0, 79, 153);}#chatgpt-mermaid-\_r_l5\_ .node tspan[font-weight="normal"],#chatgpt-mermaid-\_r_l5\_ .edgeLabels tspan[font-weight="normal"]{font-weight:600;}#chatgpt-mermaid-\_r_l5\_ .edgeLabel .label rect{opacity:1;rx:13px;ry:13px;fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-width:1px;}#chatgpt-mermaid-\_r_l5\_ .node rect,#chatgpt-mermaid-\_r_l5\_ .node circle,#chatgpt-mermaid-\_r_l5\_ .node ellipse,#chatgpt-mermaid-\_r_l5\_ .node polygon,#chatgpt-mermaid-\_r_l5\_ .node path{fill:rgb(229, 243, 255);stroke:rgba(0, 0, 0, 0.1);stroke-width:1px;}#chatgpt-mermaid-\_r_l5\_ .node rect{rx:16px;ry:16px;}#chatgpt-mermaid-\_r_l5\_ .mermaid-decision .label-container{fill:rgb(245, 250, 255);stroke:rgb(206, 219, 229);stroke-dasharray:2,2;}#chatgpt-mermaid-\_r_l5\_ .edgePaths .flowchart-link{stroke:rgb(143, 143, 143);stroke-width:1px;stroke-linecap:round;stroke-linejoin:round;}#chatgpt-mermaid-\_r_l5\_ .marker{fill:rgb(143, 143, 143);stroke:rgb(143, 143, 143);}#chatgpt-mermaid-\_r_l5\_ :root{--mermaid-font-family:-apple-system-body,ui-sans-serif,-apple-system,system-ui,"Segoe UI",Helvetica,"Apple Color Emoji",Arial,sans-serif,"Segoe UI Emoji","Segoe UI Symbol";}START1. Conversation Router2. General ResponseEND3. Information Extraction4. Category Identification &State Update5. Question PlannerPending Categories?6. Question RetrievalQuestion Available?7. Question Presentation &Advisor Input8. Answer Interpretation &State Update9. Assessment Readiness &ExecutionENDGreeting / General QueryCustomer InformationYesYesNo: Category CompleteNormal Answer / CorrectionNew Information / ConditionAmbiguousNoMissing InformationAssessment Complete

There are nine nodes, but some nodes perform multiple related operations internally.

Let's understand each one.

# **2. Explanation of the 9 nodes**

## **Node 1: Conversation Router**

Entry node

This node receives every message from the advisor.

It identifies what kind of message has been received.

Examples:

| Advisor message                  | Intent                        |
| -------------------------------- | ----------------------------- |
| Hi                               | Greeting                      |
| What can you help me with?       | General query                 |
| I have a new customer            | Start assessment              |
| Customer is 35 years old         | Customer information          |
| He has asthma                    | Medical condition             |
| He doesn't smoke                 | Answer / customer information |
| Actually, he smokes occasionally | Correction                    |
| What is medical underwriting?    | General query                 |

The router decides where the message should go.

```
                 Advisor Message
                        |
                        v
                Conversation Router
                        |
          +-------------+-------------+
          |             |             |
       Greeting     Customer       Answer/
       General      Information    Correction
          |             |             |
          v             v             v
       General      Information   Information
       Response     Extraction    Extraction
```

**Why do we need this node?**

Because every message should not trigger your stored procedure.

If the advisor says "Hi", we should respond naturally.

If the advisor says "The customer has asthma", we should begin extracting underwriting information.

## **Node 2: General Response Node**

This handles:

- Greetings.
- General insurance questions.
- Questions about the chatbot's capabilities.
- Conversational messages that don't belong to an active underwriting question.

Example:

Advisor:

> Hi.

Assistant:

> Hello! I'm your insurance underwriting assistant. Please share the customer's basic information to get started.

Another example:

Advisor:

> What information do you need?

Assistant:

> We can begin with the customer's age, gender, policy requirements and any existing medical conditions.

This node does not call either stored procedure.

It simply responds to the advisor.

## **Node 3: Information Extraction Node**

LLM node

This is where natural-language messages become structured information.

The advisor is not expected to follow a strict form.

For example:

> I have a 35-year-old male customer. He has asthma for the last three years, and he occasionally uses an inhaler.

The LLM extracts:

```
{
  "age": 35,
  "gender": "male",
  "conditions": [
    {
      "name": "asthma",
      "duration": "3 years",
      "medication": "occasional inhaler"
    }
  ]
}
```

Another example:

> He doesn't smoke, but occasionally consumes alcohol.

Extraction:

```
{
  "smoking": "NO",
  "alcohol": "OCCASIONAL"
}
```

This node should extract:

- Basic customer information.
- Medical conditions.
- Lifestyle information.
- Family medical history.
- Existing answers to underwriting questions.
- Corrections to previously provided information.

Use structured output with Pydantic so that the extracted information follows a predictable schema.

**Important:** This node extracts facts. It does not determine underwriting eligibility or premiums.

## **Node 4: Category Identification & State Update Node**

Classification + State management

This node receives the extracted information and determines which underwriting categories are applicable.

Example:

Advisor:

> The customer has asthma and his father has a history of heart disease.

Extracted information:

```
{
  "conditions": ["asthma"],
  "family_history": ["heart_disease"]
}
```

The category identification logic maps these to:

```
{    "applicable_categories": [        "respiratory",        "family_history"    ]}
```

The mapping should use your approved underwriting category taxonomy.

This node also updates the existing state.

For example, if the advisor already provided smoking information, it must be retained.

It should not replace the entire state with only the latest extracted information.

### **Why is this node separate from extraction?**

Because they perform different jobs:

- Extraction understands what the advisor said.
- Category identification determines which underwriting categories are affected.
- State update merges new information with previously collected information.

This separation makes the workflow easier to test and maintain.

## **Node 5: Question Planner Node**

Orchestration node

This is one of the most important nodes.

Its job is to decide what should happen next.

It examines:

- Which categories are applicable?
- Which categories are completed?
- Which categories are pending?
- Which category is currently active?
- Has the advisor already provided answers?
- Are there any unanswered mandatory questions?

For example:

```
{    "applicable_categories": [        "respiratory",        "family_history",        "general"    ],    "completed_categories": [],    "pending_categories": [        "respiratory",        "family_history",        "general"    ]}
```

The planner selects one category at a time.

Example:

```
Question Planner
       |
       v
Respiratory pending?
       |
       v
Select respiratory
       |
       v
Call question procedure
```

When respiratory is completed:

```
Question Planner
       |
       v
Family history pending?
       |
       v
Select family history
```

And so on.

**Remember:** The planner selects the category. Your stored procedure determines the next question within that category.

## **Node 6: Question Retrieval Node**

Stored procedure 1

This node directly interacts with:

`getquestionsresponseanswer`

Its responsibility is:

1. Get the active category.
2. Collect the existing Q&A information for that category.
3. Build the XML expected by the procedure.
4. Execute the stored procedure.
5. Parse the response.
6. Update the state with the returned question.

Example:

```
def question_retrieval_node(state):    category = state["active_category"]    category_data = state["categories"][category]    xml_payload = build_question_xml(        category=category,        questions=category_data["questions"],        answers=category_data["answers"]    )    result = getquestionsresponseanswer(xml_payload)    if result["status"] == "COMPLETE":        return {            "current_question": None,            "category_completed": True        }    return {        "current_question": result["question"],        "category_completed": False    }
```

This is illustrative; adapt the response handling to your actual procedure contract.

### **What happens when no question is returned?**

There are two possibilities:

- The active category has no more questions.
- The procedure returned an error or invalid response.

These must not be treated as the same thing.

If the category is complete, return to the Question Planner.

If the procedure fails, route to an error-handling path and do not mark the category complete.

## **Node 7: Question Presentation & Advisor Input**

This node is responsible for conversational interaction.

Your database may return:

```
{
    "question_id": "R001",
    "question": "Does the customer smoke?",
    "answer_type": "YES_NO"
}
```

But the chatbot should present it naturally:

> Does the customer currently smoke, or has he smoked in the past?

The advisor responds:

> No, he has never smoked.

The node pauses the graph and waits for the next message.

For this, use LangGraph's `interrupt()` mechanism.

```
from langgraph.types import interruptdef question_presentation_node(state):    question = state["current_question"]    advisor_response = interrupt({        "question": question["question"],        "answer_type": question["answer_type"]    })    return {        "advisor_input": advisor_response    }
```

This creates the conversational pause.

You don't need to keep the backend process running while waiting for the advisor.

## **Node 8: Answer Interpretation & State Update**

LLM + deterministic validation

This node receives the advisor's response.

It needs to understand whether the advisor has:

1. Answered the current question.
2. Corrected a previous answer.
3. Provided additional customer information.
4. Given an ambiguous response.

Example:

Current question:

> Does the customer smoke?

Advisor:

> No, he doesn't.

Interpretation:

```
{
    "type": "ANSWER",
    "question_id": "R001",
    "answer": "NO"
}
```

Another example:

Advisor:

> Actually, he smokes occasionally.

Interpretation:

```
{
    "type": "CORRECTION",
    "question_id": "R001",
    "previous_answer": "NO",
    "new_answer": "OCCASIONAL"
}
```

Another example:

Advisor:

> His father also had heart disease.

Interpretation:

```
{
    "type": "NEW_INFORMATION",
    "category": "family_history",
    "condition": "heart_disease"
}
```

The routing will be:

| Interpretation   | Next node                             |
| ---------------- | ------------------------------------- |
| Normal answer    | Question Retrieval                    |
| Correction       | Question Retrieval after updating Q&A |
| New information  | Information Extraction                |
| Ambiguous answer | Question Presentation / Clarification |

The important thing is that the current pending question must be preserved when the advisor provides unrelated information.

## **Node 9: Assessment Readiness & Execution**

Stored procedure 2

This node is reached when the Question Planner has no remaining pending categories.

Before calling the procedure, validate:

- All applicable categories have been processed.
- All mandatory questions are answered.
- No unresolved ambiguous answers exist.
- The required basic customer information is available.

If anything is missing, return to the Question Planner.

Otherwise, build the complete assessment XML and call:

`getassessment`

The procedure returns the assessment results, including the relevant eligibility, premium and underwriting information.

Then the node interprets the results and presents them conversationally to the advisor.

For clarity, you could internally split this into two functions:

```
def assessment_execution(state):    xml = build_assessment_xml(state)    return getassessment(xml)def assessment_response(state):    return explain_assessment(state["assessment_result"])
```

They can remain within one logical node initially, or become separate nodes if the assessment response becomes more complex.

# **3. Complete node responsibility summary**

| # | Node                                   | Main responsibility                               | LLM?                  |
| - | -------------------------------------- | ------------------------------------------------- | --------------------- |
| 1 | Conversation Router                    | Identify intent                                   | Yes                   |
| 2 | General Response                       | Handle greetings/general queries                  | Yes                   |
| 3 | Information Extraction                 | Extract structured facts                          | Yes                   |
| 4 | Category Identification & State Update | Identify categories and merge information         | Hybrid                |
| 5 | Question Planner                       | Select next pending category                      | Mostly deterministic  |
| 6 | Question Retrieval                     | Call question stored procedure                    | No                    |
| 7 | Question Presentation & Input          | Present question and wait                         | Hybrid                |
| 8 | Answer Interpretation & State Update   | Interpret answer, corrections and new information | Hybrid                |
| 9 | Assessment Readiness & Execution       | Validate and call assessment procedure            | No for decision logic |

# **4. How a single conversation progresses**

Let's simulate the execution.

## **Example: One customer assessment**

Advisor conversation and corresponding LangGraph nodes

Advisor — Message 1

"Hi, I have a 35-year-old customer with asthma."

**Nodes executed**

1 → 3 → 4 → 5 → 6 → 7

Assistant

"Does the customer currently smoke?"

Advisor — Message 2

"No, he doesn't smoke. His father also had heart disease."

**Nodes executed**

8 → 3 → 4 → 5 → 6 → 7

Assistant

"I've recorded that information. Does the customer consume alcohol?"

Advisor — Message 3

"Occasionally."

**Nodes executed**

8 → 6 → 7

Assistant

"Is the customer currently taking any medication for asthma?"

Advisor — Message 4

"He uses an inhaler."

**Nodes executed**

8 → 6 → 7 → 5 → 6 → 7

Assistant

"Let's now collect the remaining family medical history information."

Advisor — Final answers

"..."

**Nodes executed**

8 → 5 → 9

Assistant

"The underwriting assessment is complete. Here are the eligible policy options and corresponding premium estimates..."

The example is illustrative; the actual questions and category completion are determined by your procedures.

# **5. How Clear Chat should work**

This is handled by your frontend and backend, not by an additional LangGraph node.

When the advisor clicks Clear Chat:

1. Clear all frontend messages.
2. Reset the LangGraph state.
3. Discard the current customer profile and Q&A information.
4. Start a fresh conversation with a new thread identifier, or initialize a fresh state.

For example:

```
initial_state = {    "messages": [],    "intent": None,    "customer_profile": {},    "conditions": [],    "lifestyle_information": {},    "family_history": [],    "categories": {},    "pending_categories": [],    "completed_categories": [],    "active_category": None,    "current_question": None,    "current_answer": None,    "reconciliation_status": None,    "ready_for_assessment": False,    "assessment_result": None}
```

Do not just clear the frontend messages while keeping the old LangGraph checkpoint. That would risk mixing two customers.

For temporary memory, `InMemorySaver` is sufficient for your initial prototype. A new thread ID ensures that the new conversation does not inherit the previous state.

# **6. My recommendation: Keep these things simple initially**

I would avoid introducing:

- Multiple agents.
- CrewAI or AutoGen.
- Separate agents for each medical condition.
- Vector databases.
- Long-term memory.
- Customer database management.
- Complex multi-agent communication.

A single LangGraph with specialized nodes is sufficient.

Your actual architecture is:

## **Technology architecture**

**React Chat Interface**

Advisor sends messages and receives questions/results

**FastAPI Backend**

Receives messages, manages thread and invokes graph

**LangGraph**

9 nodes · Conditional routing · Temporary state · Question loop

**LLM**

Extraction, intent, interpretation, presentation

**Database**

Question and assessment procedures

**One final distinction:** The nine nodes are logical responsibilities, not necessarily nine separate LLM calls. For example, category identification can be deterministic, and question retrieval is just a database call.

I would build these nine nodes first, test the full single-customer conversation, and only introduce additional complexity when actual procedure behaviour requires it.
