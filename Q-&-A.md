Q1 : What is the distinct value that the SUPA proposed scope of work brings? In a few more words - what does SUPA do that other WGs in the IETF do not do? What does the IETF gain by chartering a SUPA WG? What will be lost by not chartering it?
- SUPA defines an interface to a network management function that takes high-level, possibly network-wide policies as input and creates element configuration snippets as output.
- draft-klyus-supa-proposition-01, section 1, provides a summary of the value proposition of SUPA
- SUPA provides a generic infrastructure that defines policies to control the configuration of network elements. The configuration is independent of domain, and results configurations according to YANG data models. This is described in the value proposition draft.
- will achieve an optimization and reduction in the amount of policy work (policy data models) in the IETF
  - ADD explicit text that says this
    - added in draft-klyus-supa-proposition-01
- the framework is generic and extensible - the charter needs to show that feasibility will be demonstrated by writing the framework and deriving two information models (ECA and declarative/intent-based statements, and the respective YANG data models
- no other WG in the IETF focuses on the north-bound interfaces between manager and controller
   * UNCLEAR "manager" of what? "controller" of what? Where does "orchestrator" fit in? Is there an SDN reference model assumed? And is this statement true anyway? Perhaps you are hiding behind "focuses", but other WGs are working on YANG models that have an overlap - these are the models that would use your work if it was already complete.
     - answer: The definition of policy is independent of where it is located. Other WGs are working on embedding policy in the configuration of a network element; SUPA is working defining policies that can be interpreted outside of network elements.
       * The text of this answer is fine, but doesn't address the question raise by the initial text that says "no other WG focuses on the NBI between manager and controller". That statement is too bold without explanation of what you mean by "manager" and "controller". Maybe the way to read the answer is that the original text should be deleted.

Q2 : How does the SUPA proposed scope of work relate to the other policy modelling efforts ongoing in the IETF? Does it help, does it avoid duplication?
- SUPA will learn from the policy work of existing WGs to ensure that the data models of SUPA are applicable. However, SUPA will not delay work in any existing WGs
  - More specifically, existing WGs develop solutions to solve problems in their separate domains
  - SUPA can abstract these results into a more generic and reusable form that all WGs can benefit from
  - decouples the (abstract) information model from technology-specific data models
- other policy work in the IETF is concerned with technology specific embedded policy (e.g. rules driving a packet filter or the rules driving route import or export)
- SUPA focuses on policies that drive device configurations
- Example: '_all SNMP agents in my network should drop all SNMP traffic unless it is originating or targeted to the management network_' This policy rule leads after expansion of 'all SNMP agents' and 'management network' to packet filter rules that are subsequently installed in network elements. (Note that SUPA policy is driving embedded policy (i.e., policy embedded in a configuration) in this example.)

Q3: Should the different policy modelling efforts in the IETF halt until the SUPA deliverables are completed?
- NO. See above.
- Policy is used by a range of different actors. Policy can also be embedded in a device, or defined external to the device and translated to a more specific form that a device can understand. As the SUPA information model is being developed, it is important that SUPA examine other policy-related efforts from other WGs and ensure that its information model, and derived generic YANG models, can assist the efforts from these other WGs.
  * UNCLEAR What form will this assistance take? Will you say to other WGs "come and read our drafts"? Will you say "We are developing a core abstract model that you should re-use"? Will you suggest that other WGs change their work to bring it in line with your abstract models? Or what?
      - answer: we will NOT tell WGs what to do. Ideally, our drafts fit above the work that the other WGs are doing, capturing common concepts and simplifying their work. An analogy is generalizing a model (i.e., defining a common superclass to simplify the design of its subclasses).

Q4: Why does SUPA want to work on an information model at the time the IETF moves away from information models to focus on data models?
- YANG models are proliferating. However, each YANG model is being worked on in relative isolation. This risks:
  - defining the same concepts in different ways
  - not reusing previous work
     * UNCLEAR why an information model helps here. The long-term goal of the SUPA proposition is a set of data models that provide re-usable components for, or sit on top of, application-specific data models that require to use policy. In that case there would be no further need to define the same concepts in any other data models, and it would be clear what previous work (that from SUPA) should be used. How does an information model help with this?
        - answer: an information model is independent of data repository, data definition language, query language, implementation language, and protocol. Hence, it is the mechanism for defining reusable concepts that all application-specific data models can use.

- An information model can be used to define common vocabulary and concepts that will help any implementation (including YANG data models) to better interoperate.
   * UNCLEAR. The suggestion appears to be two-fold. That an information model will help with the development of policy-related data models in languages other than YANG: are we really planning that in scope? And that YANG data models will interoperate better if there is an over-arching information model: but this implies that a) the data model will not include adequate explanation, b) the plan is for multiple, application-specific policy data models, whereas the other text implies a common policy data model that is re-used.
      - answer: An information model defines additional semantics that YANG does not define (in its current version). Such semantics depends on how the code is implemented, and the information model can give additional guidance for that implementation.

- The information model defines object classes and metadata, enabling the characteristics and behavior of such classes to be described and prescribed. This is difficult to do in an interoperable way with data models, since data models are, by definition, technology-specific.
   * UNCLEAR. I don't see why data models are technology-specific by definition. Is it not possible to produce a data model for the concept of policy? Read in conjunction with the answer to Q2 it appears that you *only* want to work on information models, although Q6 is quite clear about producing generic YANG models.
      - answer: RFC3198: "A mapping of the contents of an information model into a form that is specific to a particular type of data store or repository." SUPA is producing YANG policy models. YANG is, by definition, a technology-specific data model. The information model helps different YANG data models for different applications interoperate. Without SUPA, YANG data models built for one set of applications do not define common policies or metadata that enable them to interact with other YANG data models for other sets of applications.

Q5: What is the difference between SUPA and previous RFCs (e.g., 3060, 3460)?
   * tl;dnr! Is it possible to summarise this explanation in a way that a manager might understand?
      - SUPA is technology-neutral, previous RFCs weren't. SUPA defines a common structure from which multiple types of policy rules (e.g., ECA and declarative) can be defined and combined; this was not possible in previous RFCs. RFC3060 and RFC3460 do NOT define metadata, and do not enable policies to formally define obligation, permission, and related concepts. Finally, SUPA uses software patterns, which previous RFCs did not.

The following is a short list of main differences between SUPA and RFC3060/RFC3460:
- RFC3060 and RFC3460 are NOT strictly technology-neutral - they are in fact tightly bound to a corresponding definition of the DMTF CIM. Since that definition relies of relational concepts (e.g., keys and weak relationships), the CIM is in reality a data model (not an information model) according to RFC3198. Note also that the definition of policy rules in RFC3060 and RFC3460 is significantly different now in the DMTF CIM than when these RFCs were written. In contrast, SUPA is truly technology-neutral.
- RFC3060 and RFC3460 do NOT define an ECA policy rule; they define a CA (condition-action) rule. This means that there is no mechanism for the system to trigger when a Policy Rule should be evaluated (because there is no event clause). This makes it very difficult for applications that are dynamically creating policy rules to be written. In contrast, SUPA defines an ECA rule with metadata; the metadata can be used to describe and prescribe behavior of the policy rule.
- RFC3060 and RFC3460 do NOT define any other type of policy rule (e.g., declarative), nor do they have the provision for doing so. In contrast, SUPA is defining two types of Logic Statements; both of these can be used to implement declarative (e.g., intent-based) policies.
- RFC3060 and RFC3460 lack SUPA's PolicyStatement abstraction.
- RFC3060 and RFC3460 do NOT define metadata. They also do not define what are commonly called policy subject(s) and policy target(s), which are needed to implement deontic logic. In contrast, SUPA will define all three of these entities.
- RFC3060 and RFC3460 do NOT use software patterns. This makes their design brittle and hard to extend. For example, the composite pattern is a common design pattern that enables hierarchies to be built. RFC3060 and RFC3460 do NOT use this pattern; in contrast, SUPA does. SUPA also uses other patterns to make its design extensible and easier to understand.
- Other, lower level technical problems, are in the process of being documented.

Q6: If RFC3060 and RFC3460 failed, why will SUPA succeed?
- RFC3060 and RFC3460 did not integrate with existing technology. There were too many new concepts; the implementation was centric to the DMTF CIM, and hence carried a number of implementation choices that were specific to the DMTF and not general purpose in nature. In contrast, SUPA is being implemented in conjunction with its specification.
- RFC3060 and RFC3460 did not address a common implementation (YANG did not exist at the time). In contrast, SUPA is chartered to produce generic YANG models that can drive implementations.

Q7: What is an example of SUPA applicability?
- Dynamic service chaining. Currently, service chaining functions are statically defined, and use static data (e.g., the values in a 5- or 6-tuple) to steer traffic. If the condition that triggers the evaluation of the service chain is not matched, then nothing can be done.
Policy makes this situation more flexible and scalable.
  - Policy abstracts the condition and the action, making them substitutable at runtime and not hard-wired
  - ECA policy rules standardize logic to control the behavior of how functions in the service chain interact
  - Declarative (intent-based) policy statements defines what should be done, not how it should be done, and are less prone to technology- and vendor-specific implementation problems.
- Policies define behavior that are independent of specific services and resources, and hence, can be used to define configurations for existing IETF frameworks.

Q8: What is the connection with the intent-based policy?
    John mentioned that intent = declarative. You should expand on that.
- Intent is a declarative formalism that defines WHAT an entity (e.g., an application or operator) requires from a network, but not HOW the network should implement that request. Intent MAY have associated constraints that restrict the behavior of the intent. Intent is the opposite of imperative, or prescriptive, policy rules. It has the following characteristics and behavior:
  - Intent is invariant with respect to implementation
  - Intent is invariant with respect to the management entity that is translating intent to a form that a device can understand
  - Intent is portable across implementation choices and changes
  - Intent is NOT altered by a failed device
  - Intent defines its own context, so that it can understand across different management entities

Characteristics of non-intent (declarative) policies:
  - Contain technology-specific references (e.g., a particular device, or a port number, or a protocol id, or an IP address)
  - Defines or references commands and/or settings
  - Changes when different
    - ports, protocols, or other technology-specific choices are made
    - network providers or equipment manufacturers are made
    - technology-specific mechanisms fail
  - Does NOT contain context, so it must be EMBEDDED in a configuration file at a particular point where its context is defined

- Example of an intent-based policy:
    When anyone from Marketing accesses the Internet, perform IDP and balance traffic from this group
- Example of a non-intent-based policy:
    Match: 5-tuple-A, Action: forward on port 12, use IDP system B, use load-balancer 3

Q9: Is there a proposed charter?

- The latest version of the charter is located at http://cnds.eecs.jacobs-university.de/users/schoenw/supa/

