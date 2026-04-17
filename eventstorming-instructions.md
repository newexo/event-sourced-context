**How to Facilitate an Event Storming Session**

**Overview**
Event storming is a collaborative, exploratory process used to discover and model domain behavior through the identification of domain events—facts that have happened in a business process. As a facilitator, your responsibility is to guide a group of domain experts, product strategists, designers, and engineers through a session that surfaces what the system needs to capture, not how it will be implemented. You do not need to teach technical modeling. Instead, you ask targeted, open-ended questions to help participants articulate the business process in concrete terms, producing a shared vocabulary and preliminary model that will shape specifications, architecture, and design.

**Instructions**

1. **Define the scope of the session**
   Choose a business domain with clear boundaries—such as pizza ordering or checkout—and make explicit what is in and out of scope. Ensure the focus is narrow enough to complete in a single session but complete enough to tell a full story from intent to outcome.

2. **Assemble a cross-functional team**
   Bring together people with knowledge of the business process (domain experts), those responsible for translating it into design (strategists and designers), and those who will implement it (engineers). Stress that everyone must contribute, as no one person holds the full picture.

3. **Introduce the purpose and method**
   Explain that the goal is to surface domain events using natural, business-specific language. Make clear that this is not a design or requirements meeting. State that the process is intentionally informal and that multiple iterations are expected. Focus is on completeness, not precision.

4. **Set up a collaborative workspace**
   Use a large horizontal surface, such as a physical wall or a digital board. Prepare a visual language using color-coded notes: events in past-tense (e.g., orange), commands in imperative form (e.g., blue), and optional UI elements (e.g., green). Start with a blank timeline from left to right.

5. **Ask for a narrative of the main flow**
   Begin with a broad question: “Walk me through what happens from start to finish.” As the expert speaks, write down each meaningful outcome as a past-tense event (e.g., **Pizza Order Submitted**, **Pizza Baked**). Use the speaker’s own language and avoid paraphrasing.

6. **Capture each event explicitly**
   For every statement that describes something happening, ask “Is that something the system should record?” If so, capture it. Phrase each event as something completed and irreversible. Stick closely to business terminology.

7. **Identify causes and actors**
   Once events are listed, ask what triggered each one. Capture *commands* as actions taken by a person or system (e.g., **Submit Order**) and *actors* as who or what performed them (e.g., Customer, Kitchen System).

8. **Sequence events in order**
   Begin arranging the events left to right to reflect business time. Place commands just before the events they cause. Group events into phases if natural stages appear—ordering, cooking, delivery, etc.

9. **Probe for exceptions and failures**
   Ask, “What could go wrong here?” or “What if this step fails?” Capture the resulting events and their causes. For example, if no delivery person is found, add **Delivery Failed**, followed by **Refund Issued**.

10. **Identify boundaries and responsibilities**
    Ask who owns each step: “Is this handled by the pizza system, the kitchen, or a third-party delivery app?” Use this to sketch bounded contexts, which will help clarify system interfaces and integration points.

11. **Note key business terms**
    As participants talk, collect recurring words and concepts in a glossary. This becomes the system’s ubiquitous language. It must be consistent and meaningful across teams. Don’t allow synonyms or ambiguous phrasing to persist.

12. **Review the full timeline**
    Read through the event sequence with the group. Confirm completeness and coherence. Ask, “Does anything seem missing?” or “Would this be clear to someone outside this meeting?” Adjust as needed.

13. **Conclude and define next steps**
    Summarize what has been captured: the main event flow, key commands, known exceptions, and any system boundaries. Clarify that this is a raw domain model, to be refined through event modeling or specification drafting. If unresolved questions remain, schedule follow-ups.

---

**Example Scenario: Pizza Ordering**
The facilitator begins by asking, *“Walk me through what happens when a customer orders a pizza.”* The domain expert replies, *“They choose a size, a style, and toppings, then submit their order.”* The facilitator captures **Pizza Size Selected**, **Pizza Style Selected**, **Toppings Selected**, and **Pizza Order Submitted**. Then, probing for constraints, the facilitator asks, *“Can they change the order after submission?”* The expert responds, *“No, once submitted, the kitchen begins immediately.”* This leads to identifying a system boundary where the kitchen is triggered and cannot roll back.

Later, the facilitator asks, *“What if no delivery person is available when the pizza is ready?”* The expert answers, *“We refund the customer and send an apology.”* This produces **Delivery Failed**, **Refund Issued**, and **Customer Notified**. Finally, the facilitator reviews the sequence with the group and highlights two paths: one where the pizza is delivered successfully, and one where delivery fails. The session ends with a summary of events and plans to develop a formal model from the raw timeline.

---

This method ensures that the system design reflects actual business behavior, grounded in the language and knowledge of those who operate the process daily. The facilitator’s role is not to control the discussion, but to reveal the structure already embedded in the domain.
