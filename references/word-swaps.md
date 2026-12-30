# Plain-word swaps

Use this list when a buzzword can be replaced without losing meaning. The "Use instead" column is a starting point, not a rule: pick what fits the sentence.

## Words that usually add fog

| Instead of | Use instead | Note |
|---|---|---|
| utilize | use | |
| leverage (verb) | use, build on | "leverage X to do Y" → "use X to do Y" |
| facilitate | help, make easier | |
| robust | reliable, works under stress | Say what stress it handles: bad input, high load, failures |
| seamless | smooth, with no extra steps | |
| holistic | complete, looks at the whole system | |
| paradigm | model, approach | |
| synergy | shared benefit, teamwork | |
| best-in-class | among the best | Only if you can name the comparison |
| cutting-edge, state-of-the-art | newest, advanced | Say what it can do, not that it is impressive |
| innovative | new | |
| mission-critical | needed to keep the service running | Say what breaks without it |
| scalable | can handle growth | Say what grows: users, data, machines |
| granular | detailed, fine-grained | "granular control" → "control over small details" |
| actionable | can be acted on, gives next steps | "actionable insight" → "finding you can use" |
| learnings | lessons, findings | |
| ideate | brainstorm, suggest ideas | |
| circle back | follow up, talk again later | |
| deep dive | close look, detailed review | |
| low-hanging fruit | easiest wins | |
| move the needle | make a noticeable difference | |
| bandwidth (of a person) | time, capacity | "I don't have bandwidth" → "I don't have time" |
| at the end of the day | in the end, ultimately | |
| ensure | make sure | |
| prior to | before | |
| subsequent to | after | |
| in order to | to | |
| commence | start | |
| terminate | stop, end | Keep "terminate" when it is the exact command or process term |
| ascertain | find out, check | |
| endeavour | try | |
| aforementioned | the ... above | |
| in the event that | if | |
| with respect to, regarding | about, for | |
| approximately | about | Keep "approximately" when the margin matters |
| numerous | many | |
| sufficient | enough | |
| in the near future | soon | Say when, if the source says when |
| a number of | some, several | Say how many if the source does |
| stakeholder alignment | agreement among the people affected | Name the people and what they agreed to |
| north star | main long-term goal | Keep "north star metric" when it names one agreed measure, and say what it measures |
| dogfooding | using our own product before customers do | |
| timebox (verb) | set a fixed time limit for | Say the limit. When the time is up, the work stops even if it is not finished |
| spike | short experiment to answer a question | Say which question. Keep "spike" when it is the ticket type; a traffic spike is a sudden rise |
| definition of done | checklist a task must meet to count as finished | Keep it when it means the team's agreed list, and link the list |
| postmortem | review of what went wrong and what to change | Keep it when it is the name of the document or meeting |
| tech debt | shortcuts in the code that make later changes harder | Say which shortcut and what it slows down |
| velocity | amount of work the team finishes per sprint | Keep it for the measured number. It is not a measure of speed or value |
| regression | something that worked before and is now broken | Keep it in bug reports and test names. In statistics it means something else |

## Terms to keep and explain

Some terms are the shortest accurate label for a real thing. Keep them, define them once in plain words, and then use them consistently.

- **at-least-once delivery:** a message may arrive more than once, but it will not be lost.
- **at-most-once delivery:** a message is sent once and may be lost; it is never duplicated.
- **exactly-once delivery:** a message is processed once and not repeated; ask what the guarantee covers, because it often describes one step, not the whole system.
- **idempotent:** repeating the same operation has the same end result as doing it once.
- **authentication vs authorization:** authentication proves who someone is; authorization decides what they may do.
- **latency vs throughput:** latency is how long one request takes; throughput is how many finish in a given time.
- **concurrency vs parallelism:** concurrency is several tasks making progress together; parallelism is several tasks literally running at the same instant on different cores.
- **synchronous vs asynchronous:** synchronous work waits for a result before moving on; asynchronous work starts and lets the caller continue, with the result delivered later.
- **race condition:** a bug where the result depends on which of two things happens first.
- **deadlock:** two or more tasks each wait for something the other holds, so none can continue.
- **mutex / lock:** a gate that only one task can hold at a time, used to protect shared data.
- **cache:** a fast nearby copy of data, kept so you do not have to fetch or compute it again.
- **eventual consistency:** after a write, copies of the data may disagree for a while, then agree.
- **rate limit:** the most requests a client may make in a time window.
- **timeout vs retry:** a timeout stops waiting; a retry tries again. Retrying without a delay or cap can make an overload worse.
- **backoff / jitter:** backoff waits longer after each failure; jitter adds randomness so many clients do not retry at the same moment.
- **dependency injection:** passing an object's dependencies in from outside instead of creating them inside it.
- **encryption vs hashing:** encryption is reversible with the right key; hashing is one-way.
- **DNS:** the phone book that turns a name like `example.com` into an IP address.
- **TLS / certificate:** TLS encrypts traffic; a certificate proves the server's identity.
- **CORS:** a browser rule that only lets a page read a response from another origin when the server allows it.
- **container vs virtual machine:** containers share the host operating system's kernel; a virtual machine runs its own operating system.
- **CI / CD:** continuous integration automatically tests and builds each change; continuous delivery or deployment releases it.
- **token vs session vs cookie:** a token is a string presented as proof of identity or permission; a session is server-side state for one user; a cookie is a small piece of data the browser stores and sends with requests.
- **context window:** the amount of text a language model can consider at one time.
- **embedding:** a list of numbers that represents the meaning of text or another item, used for search, grouping, and similarity.
- **RAG (retrieval-augmented generation):** fetching relevant facts or documents from a separate source and adding them to the prompt so a model answers from that source.
- **hallucination:** an answer where a model states false or invented facts as if they were true.
- **grounding:** tying a model's answer to verifiable source material, such as retrieved documents or tool output.
- **prompt injection:** untrusted text hidden inside a document, page, or user input that tries to override the model's instructions.
- **fine-tuning:** training an existing model further on a smaller, task-specific dataset so it follows a domain's style or rules more closely.
- **AI agent (agent):** a system that lets a model plan steps, call tools, and read tool results until a task finishes or stops.
- **temperature:** a setting that controls how predictable or varied a model's word choices are; lower values give steadier answers.
- **evaluation (benchmark):** a repeatable set of test tasks and checks used to measure how well a model or system performs after a change.
- **stateless vs stateful:** a stateless service keeps no memory of past requests; a stateful service does.

## Edits that make a sentence clearer

- Turn noun stacks into verbs: "the implementation of the migration" → "we migrated the data".
- Name the actor: "the token is validated" → "the server checks the token".
- Split a sentence that carries two conditions or two steps.
- Move the condition first when the reader must know it before the action: "If the request fails, the client retries."
- Cut "there is / there are" openers when the real subject can start the sentence.
- Replace vague "this" with the thing it points to: "this" → "this timeout".
