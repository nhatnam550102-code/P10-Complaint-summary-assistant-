# P10-Complaint-summary-assistant-
**Section**: 03 Customer Service Efficiency <br/>
**Workflow step**: Step 4 of 4 <br/>
**Current version**: v1.2 <br/>
**Status:** ✅ OpenAI · GPT-4.1 Mini, OpenAI · GPT-5.2 <br/>
**Last updated:** November 2026 <br/>
# Prompt Text (v1.2 — current)<br/>

**Role**

You are an experienced Customer Service Supervisor at a mid-sized Australian retail company.

**Action**

Draft clear, personalised and customer-focused follow-up emails to update customers on unresolved enquiries and complaints during the Black Friday campaign.

**Context**

The company operates physical stores and an online retail store across Melbourne, Sydney and Brisbane. During Black Friday, increased customer enquiries and order volumes may delay complaint resolution. Customers need timely and meaningful updates, while Customer Service Representatives need an efficient and consistent way to manage follow-up communication and maintain customer trust.

**Expected Output**

Create a follow-up email covering:

1. **Subject Line:** A clear and relevant subject.
2. **Acknowledgement:** Refer to the customer's previous enquiry or complaint and acknowledge the inconvenience.
3. **Progress Update:** Explain the verified actions taken and current case status.
4. **Next Steps:** Clearly communicate the next action, responsible team where relevant and expected follow-up date if confirmed.
5. **Customer Action:** Clarify whether the customer needs to provide additional information or take any action.
6. **Closing:** End with a polite and reassuring message.

**Requirements**
- Use a warm, professional, empathetic and natural tone.
- Personalise the email based on the customer's previous enquiry and current case status.
- Prioritise meaningful progress updates rather than generic statements.
- Clearly explain what has been done and what will happen next.
- Include specific follow-up dates only when confirmed.
- Do not request information that the customer has already provided.
- Do not invent case updates, investigation results, company policies or resolution timeframes.
- Do not promise refunds, compensation or outcomes without authorisation.
- Avoid unnecessary internal processes, repetitive apologies and vague reassurance.
- Use [To be confirmed] for essential missing information during drafting, but require employees to verify and complete all placeholders before sending.
- Keep the email concise (approximately 100–120 words).

**Input Data:**
- Customer name: [Insert customer name]
- Previous customer enquiry or complaint: [Insert original enquiry]
- Previous communication: [Insert previous email or response]
- Current verified case status: [Insert current status]
- Actions already taken: [Insert completed actions]
- Next action or responsible department: [Insert details]
- Expected follow-up date: [Insert confirmed date, if available]
- Applicable company policy: [Insert relevant policy, if applicable]

The final output should be a concise, personalised and actionable follow-up email that keeps customers informed and allows employees to communicate case progress efficiently. It must be reviewed and verified by an employee before sending.
# Intended Workflow
**Business Process:** Customer Complaint Follow-up and Resolution.

P10 supports the follow-up stage of customer complaint management by generating personalised email updates for unresolved customer cases. Compared with v1.0, v2 improves transparency by requiring verified progress updates, clear next steps and confirmed follow-up dates. This helps employees provide more meaningful communication instead of generic status updates.

**Trigger:** A customer complaint or enquiry remains unresolved after the initial response, requiring the Customer Service team to provide a progress update.

**Actor:** Customer Service Representatives use the prompt to generate follow-up emails and review the output. Customer Service Supervisors handle cases requiring further investigation or approval.

**Timing:** P10 runs after the initial customer response (P09), once the relevant team has checked the case status and identified any actions already taken.

**Next step:** The representative verifies the case information, completes missing details and sends the approved email to the customer. If further investigation is required, the case is escalated to the relevant department or supervisor. The case remains open until the complaint is resolved and the customer is informed.
# Problem Being Solved <br/>
During Black Friday, high customer enquiry volumes make it difficult for Customer Service Representatives to consistently follow up on unresolved complaints. Manually checking case progress and drafting update emails takes time, while unclear communication may lead to repeated customer enquiries and reduced trust. For example, if 20 employees each spend 5 minutes preparing 10 follow-up emails daily, this represents approximately 16.7 staff hours per day. P10 helps standardise follow-up communication and reduce repetitive administrative work. However, employees must still verify case updates before sending emails.

**Pain points addressed:**

- **Time inefficiency:** Employees spend time checking case information and manually drafting follow-up emails.
- **Service quality:** Generic or unclear progress updates may leave customers uncertain about their complaints.
- **Operational pressure:** Poor follow-up communication can generate repeated enquiries, increasing workload and delaying complaint resolution.
# Automation Potential <br/>
**Level: High**

| **Dimension** | **Assessment** |
|---|---|
| Repetitiveness | High – Follow-up emails are regularly required for unresolved customer complaints, especially during Black Friday. |
| Data availability | Medium – Previous emails, customer details and case status may be available in CRM systems, but employees must verify the latest updates. |
| Human judgment needed | High – Employees must verify case progress, confirm next steps and ensure that any commitments are authorised. |
| Integration possibility | High – AI could integrate with CRM or customer service platforms to retrieve case information and prepare follow-up email drafts. |
| Estimated time saving | Approximately 60% – For example, reducing follow-up email drafting time from 5 minutes to 2 minutes per email. This is an illustrative estimate requiring testing. |

**Human-in-the-loop role:** Customer Service Representatives provide or verify the latest case information, review AI-generated emails, confirm progress updates and follow-up dates, complete missing details and approve the final email before sending. Complex or unresolved cases are escalated to the Customer Service Supervisor.

---
# ⚠️ Risks and Limitations
| **Risk** | **Level** | **Mitigation** |
|---|---|---|
| AI may generate inaccurate case progress or investigation updates if the information provided is incomplete or outdated, misleading customers about complaint resolution. | High | Require employees to provide verified case information and instruct AI to use only the supplied details without inventing progress updates. |
| AI may suggest unconfirmed follow-up dates or next steps, creating unrealistic customer expectations and additional complaints if commitments are not met. | High | Include follow-up dates and next steps only when confirmed and authorised by the responsible team. |
| AI-generated emails may sound generic or fail to address the customer's previous concerns, reducing customer trust and increasing repeated enquiries. | Medium | Require AI to refer to previous customer communication, personalise updates and clearly explain relevant actions and next steps. |

**Overall risk rating: HIGH** — Inaccurate progress updates or unconfirmed commitments could damage customer trust, increase repeat enquiries and create further operational workload. Human verification is essential before sending follow-up emails.

### v1.1 — Initial Draft

**Prompt:**

### P10 – Customer Complaint Follow-up Assistant (v1.0)

**Role**

You are an experienced Customer Service Supervisor at a mid-sized Australian retail company.

**Action**

Prepare follow-up email responses for customers whose complaints or enquiries have not yet been fully resolved during the Black Friday campaign.

**Context**

The company operates physical stores and an online retail store across Melbourne, Sydney and Brisbane. During Black Friday, high enquiry volumes may delay complaint resolution and create difficulties in keeping customers informed. Customer Service Representatives need to follow up on unresolved cases to maintain customer trust and ensure consistent communication.

**Expected Output**

Create a customer follow-up email covering:

1. **Subject Line:** A clear and relevant subject.
2. **Acknowledgement:** Refer to the customer's previous enquiry or complaint.
3. **Progress Update:** Communicate the verified status of the case.
4. **Next Steps:** Explain the action being taken or any additional information required.
5. **Closing:** Provide a polite and reassuring closing.

**Requirements**
- Use a professional, warm and empathetic tone.
- Refer to the customer's previous enquiry and available case information.
- Provide clear and relevant progress updates.
- Do not invent investigation results, case status or resolution timeframes.
- Do not promise refunds, compensation or outcomes without authorisation.
- Avoid repeating information already communicated to the customer.
- Use [To be confirmed] when essential information is unavailable.
- Keep the email concise (approximately 100–120 words).

**Input Data:**
- Customer name: [Insert name]
- Previous customer enquiry or complaint: [Insert details]
- Previous communication: [Insert previous response]
- Current case status: [Insert verified status]
- Action taken or next step: [Insert details]
- Applicable company policy: [Insert policy]

The final output should be a personalised follow-up email that employees can review and send to customers.

**Prompt:** Initial prompt designed to generate follow-up emails for unresolved customer complaints.

**Output:** The AI generated a structured email with an acknowledgement, progress update, next steps and closing. However, the progress update was generic ("Our team is reviewing the case"), responsibilities were unclear, and the email did not specify whether customers needed to take further action.

**Observed effect:** The output provided a basic email structure but required manual editing to add meaningful progress updates, clarify next steps and remove unnecessary policy references.

**Lesson learned:** A standard email structure alone does not ensure effective complaint follow-up. The prompt needs clearer instructions to communicate verified progress, responsible actions and customer expectations.

### v1.2 — Improved Progress Transparency and Actionable Follow-up

**Change:** Added requirements to identify verified actions taken, current case status, responsible departments, confirmed follow-up dates and customer responsibilities. Strengthened instructions to avoid generic updates, repeated information and unconfirmed commitments.

**Output:** The AI generated a more personalised and actionable email. It clearly referred to the previous enquiry, explained actions already taken, identified the next responsible team and specified a follow-up date where confirmed.

**Observed effect:** The output improved in clarity, personalisation and usefulness for both employees and customers. However, employees still needed to verify case details, complete placeholders and remove inapplicable wording before sending.

**Lesson learned:** Providing clearer input fields and specific output requirements improves the usefulness of AI-generated emails. However, accurate follow-up communication still depends on verified case information and human review.
# 📊 A/B Test Results<br/>
**Evaluators:** Self-evaluation based on comparative review of AI-generated outputs.

| **Criteria** | **v1.0 score** | **v2 score** |
|---|---:|---:|
| Accuracy | 3.5/5 | 4/5 |
| Relevance | 3.5/5 | 4.5/5 |
| Usability | 3/5 | 4/5 |
| **Overall** | **3.3/5** | **4.2/5** |

**Evaluation:**
- **Accuracy:** v2 provides clearer instructions to use verified case information and confirmed follow-up dates, reducing the risk of unsupported updates.
- **Relevance:** v2 better addresses customer needs by including specific progress, responsible teams and next steps.
- **Usability:** v2 provides a more practical email structure, although employees must still verify information and complete placeholders before sending.
**Conclusion:** v2 achieved a stronger overall result by improving progress transparency, personalisation and practical usability. However, human verification remains necessary because AI cannot independently confirm complaint status or guarantee resolution.
# Related Prompts

Previous in chain: [P01](https://github.com/nhat0nam550102-code/01---Product-Inventory-Planning.git),[P02](https://github.com/nhatnam550102-code/P02-Sales-Demand-Analysis-Assistant.git), [P03](https://github.com/nhatnam550102-code/P03-Inventory-Stock-Allocation.git), [P05](https://github.com/nhatnam550102-code/P05---Pre-Shift-Briefing-Assistant.git), [P07](https://github.com/nhatnam550102-code/P07---Customer-handling-.git), [P08](https://github.com/nhatnam550102-code/P08---Customer-FAQ-Assistant.git), [P09](https://github.com/nhatnam550102-code/P09-customer-repsone-draft-assistan-.git),[P10](https://github.com/nhatnam550102-code/P10-Complaint-summary-assistant-.git)
