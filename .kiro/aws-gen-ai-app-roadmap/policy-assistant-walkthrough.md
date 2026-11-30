# Policy assistant: walkthrough wording draft

Draft for review. Nothing here is in `content/gen-ai/policy-assistant.json`
yet.

## What changes

Today each step is a decision record: "The decision" states a fork ("Whether
X or Y"), "Why" argues for one branch. Read in sequence, that is 20 separate
arguments. Nothing says what the previous step left you with or why this step
comes next.

The two fields keep their jobs but are written as one guided story:

- **The step** (was "The decision"). Where you are in the build, what problem
  just showed up, and what you are about to do. Second person, present tense.
  The first sentence connects to the previous step.
- **Why it matters** (was "Why"). What goes wrong without this step, tied
  back to the brief: the stale citation in "Breaks when", or one of the three
  checks in "Done means". It names the losing choice once, plainly.

How the two relate: the step is the move you make, and why it matters is what
that move protects. Both point back to the brief, which stays on screen for
the whole walkthrough.

Also removed from every "Why": the closing "Configuration: the lesson is..."
and "This is configuration: there is no call to run" lines. The workbench
button (Run or Check) already says whether a step is runnable, so these lines
were scaffolding talking about itself.

## The arc

The 20 call steps fall into five parts. A short part label above the step
title ("Part 2 of 5 · Getting the documents in") would give orientation
without the full step list. That needs a small schema and renderer change,
so it is a separate decision from the wording.

1. **Choosing the approach**: step 2
2. **Getting the documents in**: steps 3–9
3. **Answering with a source**: steps 10–11
4. **Locking it down**: steps 12–15
5. **Keeping it good, and fixing it when it isn't**: steps 16–21

Two structural issues to decide:

- **Steps 2 and 10 make the same argument.** Both explain retrieval over
  fine-tuning. The draft keeps that argument in step 2, and step 10 covers
  only the two clients.
- **The order of part 2 is out of build order.** Parsing (4) is a setting on
  a data source, which belongs to the knowledge base created in step 5. Build
  order would be: bucket (3), managed knowledge base (5), embedding model (7),
  chunking (6), parsing (4), metadata (8), incremental ingest (9). The draft
  below is written for that order. If you keep the current order, the
  bridging sentences in 4–7 need adjusting.

---

## 2. Retrieval, not a fine-tune

**The step.** Before you build anything, decide where the answers come from.
An employee asks about parental leave in Germany, and the answer has to come
from the current HR policy and say which file it came from. You'll set up a
knowledge base and the bucket that feeds it: the assistant looks the policy
up each time it answers instead of remembering it.

**Why it matters.** Legal edits a policy most weeks. A fine-tuned model learns
January's wording and keeps quoting it in March, and it can't tell you which
file it learned it from. That is the stale, uncited answer in "Breaks when".
Fine-tuning changes how a model behaves. It is the wrong tool when the facts
move and every answer needs a source. Retrieval reads the current file at
answer time, so Tuesday's edit is live on Wednesday and the citation points
at a real document. Every later step builds on this choice.

## 3. The corpus bucket stays in the EU

**The step.** The knowledge base needs somewhere to read the policy PDFs
from. You'll create that bucket in an EU Region, with a lifecycle rule so old
versions age out instead of piling up.

**Why it matters.** The company won't let document text, embeddings, or the
model call leave the EU. Residency is about where the bytes sit, so the
simplest way to keep that promise is one bucket, in one Region you can name,
and no copies. A second bucket, a cache, or a third-party tool you can't pin
to a Region breaks the promise quietly. Superseded versions that never expire
are where February's policy would still be sitting when someone retrieves it.

## 5. A managed knowledge base, not a store you run

**The step.** With the PDFs in place, something has to turn them into
searchable chunks and keep them searchable. You'll point a managed Bedrock
knowledge base at the bucket, and AWS runs the vector store and the ingest
for you.

**Why it matters.** This is a few hundred PDFs that change weekly, not a
search platform. Running your own OpenSearch cluster, ingest workers, and
embedding calls means operating infrastructure the job doesn't need, and
every piece you run is one more place ingest can fall behind and serve a
stale policy. Bring your own store when you already operate one or need
control the managed store doesn't give you. Here you have neither reason.

## 7. One embedding model, matching dimension

**The step.** The knowledge base turns each chunk into a vector, and it does
the same to the employee's question. You'll pick that embedding model, Titan
Text Embeddings, and create the index at the width Titan writes.

**Why it matters.** The question and the documents are only comparable if the
same model, at the same dimension, embedded both. A mismatched index either
fails ingest on the dimension or returns results that look plausible and are
nonsense. Changing the model later is not a setting change. It means a full
rebuild of the index, so you decide it once, now.

## 6. Hierarchical chunking, locked at creation

**The step.** Next, decide how each PDF is cut into the pieces that get
embedded. You'll use hierarchical chunking, which keeps each passage attached
to the heading above it.

**Why it matters.** "Sixteen weeks" is only an answer if it arrives with "in
Germany" and "for the second child", and those words usually live in the
heading, not the paragraph. Fixed-size chunks cut a clause loose from the
heading that scopes it, and the model cites a number without its conditions.
Chunking is fixed when the data source is created. Changing it later means a
new data source, a re-ingest, and a cutover.

## 4. Parse tables and headings before chunking

**The step.** Chunking keeps passages with their headings, but a leave
policy is mostly a table. You'll turn on advanced parsing so tables and
headings are read as structure before any chunk is cut.

**Why it matters.** The default parser reads a PDF as one stream of text and
tears tables down the middle, so "16" ends up under the wrong row. The model
then cites a figure that was never in any policy, with a real file name
attached, which is worse than no answer. Like chunking, parsing is set on
the data source and needs a re-ingest to change, so it goes in before the
first document does.

## 8. Department metadata, filtered before similarity

**The step.** Every department's documents now sit in one index, but HR may
read the leave policy and security may not. You'll tag each PDF with a
`department` attribute in a sidecar file beside it, and filter on that
attribute in the retrieve call.

**Why it matters.** This is the second check in "Done means": a security
employee retrieves nothing from HR-only documents. The filter runs before the
similarity search, so the wrong department's text is never retrieved at all.
A prompt instruction like "only use HR documents" comes too late, because by
then the security paragraphs are already in the context. Every document needs
the key. A file without it is silently dropped from every filtered search,
and nothing tells you.

## 9. Incremental ingest on weekly edits

**The step.** The corpus is built. Now keep it current. You'll add an
EventBridge rule that starts an ingestion job whenever a policy lands in the
bucket, and a deletion policy that removes the vectors of a deleted file.

**Why it matters.** This step is the direct defence against "Breaks when".
With a weekly rebuild, an edit made on Tuesday isn't searchable until the
rebuild runs, and every answer in between comes from last week's text. Ingest
on change closes that gap. Deletion matters just as much: if a removed
policy's vectors stay in the index, the superseded policy stays citable.

## 10. Retrieve, then Converse

**The step.** The corpus is ready, so ask it a question. You'll retrieve the
relevant chunks, then pass them to a model with Converse, and run the call to
see both halves work.

**Why it matters.** Retrieve and Converse live on different clients: Retrieve
on `bedrock-agent-runtime`, Converse on `bedrock-runtime`. Send one to the
other's client and the error reads like a malformed request, not a wrong
address, which is an easy afternoon to lose. Building the two halves by hand
once also shows you exactly what the managed call in the next step does for
you.

## 11. Citations on the answer

**The step.** The answer is useless to the employee without the file it came
from. You'll replace the two calls with RetrieveAndGenerate, which retrieves,
prompts, and generates in one call and returns the citations with the answer.

**Why it matters.** "What they need back" is an answer that names the file
and the section, and here the citation is the product. Assembling the prompt
and attaching citations yourself is only worth it when you need control over
the prompt. Without that need, it is more code that can drop a citation.
RetrieveAndGenerate attaches citations for you. A guardrail is not applied
automatically on this call: you pass it explicitly, which is the next step.

## 12. A guardrail, on a published version

**The step.** The assistant answers with sources. Now make sure the answer
actually matches those sources. You'll add a guardrail with contextual
grounding and prompt-attack filtering, publish a numbered version, and point
production at that number.

**Why it matters.** Grounding catches an answer the retrieved text doesn't
support, which is the fluent-but-wrong failure. Prompt-attack filtering runs
on the retrieved documents too, because an instruction planted inside a PDF
in the corpus arrives through retrieval, not from the employee. Production
calls a numbered version because DRAFT changes whenever someone edits it,
and a live workload should never run against a half-finished edit.

## 13. IAM for the model, the profile, and the guardrail

**The step.** Something has to be allowed to call the model. You'll write the
Lambda's role so it can invoke one model and the EU inference profile, and
add a condition so a call without the guardrail is denied.

**Why it matters.** A wildcard model permission means anything that holds the
role can call any model, in any Region the profile allows. Scoping the role
to the model and profile ARNs keeps the call inside the EU path you designed.
The guardrail condition means skipping the guardrail is impossible, not just
discouraged: a caller that forgets it gets AccessDenied. The sandbox has no
credentials, so you check the policy's shape rather than triggering a real
denial.

## 14. PrivateLink to bedrock-runtime

**The step.** The Lambda runs in the company VPC, which has no public
internet route. You'll add an interface VPC endpoint for `bedrock-runtime`,
with an endpoint policy, so the model call stays on the AWS network.

**Why it matters.** The brief says the assistant is only reachable from the
company network, and the model call shouldn't leave it either. Without the
endpoint you get the classic "works on my laptop, times out in the subnet":
the laptop has internet access and the VPC Lambda doesn't. The endpoint
policy limits what the endpoint itself can be used for, so it is part of the
design, not a later hardening task.

## 15. A gateway in front

**The step.** Employees reach the assistant through an internal application.
You'll put API Gateway in front of the Lambda. The gateway authenticates and
throttles each request, and only the Lambda behind it can call Bedrock.

**Why it matters.** The application sends a user token to the gateway and
never holds an AWS credential. If the front end is compromised, the attacker
gets the gateway's narrow surface, not direct access to Bedrock. There are no
AWS credentials in a browser, ever, and this is the step that makes that true.

## 16. The prompt is a versioned template

**The step.** The system works end to end. Now make it safe to change.
You'll move the prompt out of the Lambda into Bedrock Prompt Management and
have the code reference a prompt id and version.

**Why it matters.** A prompt string edited inside the Lambda ships with a
code deploy, with no record of who changed the words or why, and no way to
roll back the prompt without rolling back the code. A "no change" deploy
that quietly altered the prompt is a common cause of a quality drop nobody
can explain. A versioned template makes each prompt change its own reviewed
artifact, which is what the next steps measure.

## 17. Score retrieval and the answer separately

**The step.** Before you can block a worse prompt, you need a way to measure
"worse". You'll set up an evaluation that scores retrieval and generation as
separate layers.

**Why it matters.** A single accuracy score can't tell a retrieval failure
from a model failure, and a good paragraph about the wrong file is a
retrieval failure. Context recall and context precision score the retrieval.
Faithfulness and answer relevance score the answer. Together they tell you
whether to fix the filter, the chunking, or the prompt.

## 18. Invocation logs, encrypted, watched

**The step.** You'll also want to see what the assistant was actually asked.
You'll turn on invocation logging, encrypt the log group with a
customer-managed KMS key, set retention and least-privilege readers, and turn
guardrail trace off in production.

**Why it matters.** Invocation logging is off by default, and when it's on,
the logs contain the raw question, which may include an employee's name or a
case detail. So the logs get the same care as the documents. Macie watches
any S3 export for the same reason. Guardrail trace returns the exact text a
guardrail matched, which is useful while debugging and a leak in production.

## 19. The publish gate blocks on an eval drop

**The step.** Now connect the measurement to the release. You'll add a
pipeline stage that runs the evaluation on every prompt or model change and
blocks the publish if the score drops below the current version's.

**Why it matters.** This is the third check in "Done means": a prompt that
makes citations worse doesn't publish. A reviewer can approve the intent of a
change, but only the eval can show it didn't get worse. Putting the gate in
the pipeline means a confident but weaker prompt is stopped automatically,
not caught by whoever happens to be watching.

## 20. ThrottlingException is a quota question first

**The step.** The assistant is live, and one morning it starts returning
ThrottlingException at what looks like a low request rate. You'll work
through the checks in the order that finds the cause fastest.

**Why it matters.** The reflex is a tighter retry loop, and that turns
throttling into a retry storm. Bedrock quotas are measured in tokens per
minute, not requests, so a few long-context calls can use up the quota while
the request count looks tiny. Start by comparing CloudWatch token usage with
Service Quotas. Then set maxTokens so each call reserves only what it needs,
spread bursts with a cross-Region profile inside the EU, and smooth traffic
with a queue. Provisioned throughput is the last step, for when usage really
does sit at the limit. The sandbox can't produce a real throttle, so this
step is the checklist.

## 21. When the right document never comes back

**The step.** The last step is the failure the whole build was designed
against: an employee gets no answer, or an answer from the wrong department's
policy. You'll run the retrieve call, see the empty result, and check the
knowledge base before you touch the prompt or the model.

**Why it matters.** When retrieval fails, the prompt and the model are the
last things to check, not the first. Work back through the build. Is the
department filter excluding the document, or is a missing metadata key
dropping it (step 8)? Was the edit actually ingested, or is the sync behind
(step 9)? Did someone change the embedding model without rebuilding the index
(step 7)? Each earlier step exists to prevent one of these, which is why this
step closes the walkthrough.
