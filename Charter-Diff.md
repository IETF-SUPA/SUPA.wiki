Note: A side by side Diff can be found at https://github.com/IETF-SUPA/SUPA/blob/master/Diff_SUPA_CHARTER1.pdf
(Please zoom in or download the pdf versoin by clicking "Raw".)




INTRODUCTION, paragraph 0:
OLD:

 SUPA CHARTER PROPOSAL (2015-08-07)

NEW:

 SUPA CHARTER PROPOSAL (2015-08-18)


INTRODUCTION, paragraph 1:
OLD:

 Policy is an important configurable component in the delivery of services
 and the operation of networks. Operators want and need to be able to
 determine the policies that apply to their different customers and to the
 equipment that comprises their physical and virtual networks. As policy
 spans such a wide range of services and device types, it will be helpful
 if there is a common way of expressing and describing policies that is
 uniform and consistent in all environments. Such an approach will help to
 avoid configuration errors that arise from confusion between different
 systems, will enable easy understanding of policies that apply in
 different environments, will make the implementation of policy-based
 systems quicker and cheaper, and will facilitate the rapid development of
 standards-based data models that include policy elements.

NEW:

 Policies are a set of rules that define how services are designed,
 delivered and operated within an operator's networking environment. As
 such, policies play a critical role in the automated service delivery and
 operational procedures.  Operators want and need to be able to define the
 policies that apply to their different customers and to the equipment that
 comprises their physical and virtual networks. Policies usually span a
 wide range of services that are supported by various technologies: thus, a
 common way for expressing and describing policies that is uniform and
 consistent regardless of the nature of the networking environment is
 likely to facilitate the overall service delivery procedure and operation.
 Such an approach will minimize the risk of configuration errors that arise
 from confusion between different systems, will enable easy understanding
 of policies that apply in different environments, will make the
 implementation of policy-based systems quicker and cheaper, and will
 facilitate the rapid development of standards-based data models that
 include policy elements.


INTRODUCTION, paragraph 2:
OLD:

 SUPA (Simplified Use of Policy Abstractions) defines a model to interface
 with a network management function (within a controller, an orchestrator,
 a network element) that takes high-level, possibly network-wide policies
 as input. SUPA will not define what the function does with that input but
 anticipates that it will ultimately result in network configuration
 changes.

NEW:

 SUPA (Simplified Use of Policy Abstractions) defines a data model, to be
 used to represent high-level, possibly network-wide, policies, which can
 be input to a network management function (within a controller, an
 orchestrator, a network element). We anticipate that processing that input
 will result in network configuration changes. SUPA however will not deal
 with the definition of the specific network configuration changes but with
 how the configuration changes are applied (e.g. who is allowed to set
 policies, when and how the policies are activated, changed or
 de-activated)


INTRODUCTION, paragraph 3:
OLD:

 Practically, SUPA will define generic YANG data models to encode policy,
 which can point to device-, technology-, and service-specific YANG models
 of other working groups.

NEW:

 Practically, SUPA will define base generic YANG data models to encode
 policy, which will point to device-, technology-, and service-specific
 YANG models developed in other working groups.  The SUPA framework defines
 how to construct policy rules for Environment and Administrative layers
 within one or more Management domains, where Environment layer describes
 functional configuration policies for domain network elements (specific
 protocols, functions) and Administrative layer describes administrative
 non-functional access/management policies across domain network elements
 (user privileges, administrative states).


INTRODUCTION, paragraph 5:
OLD:

 The SUPA working group will develop a model for expressing policy at
 different levels of abstraction.  Specifically, three model fragments are
 envisioned: (i) a generic model that defines concepts and vocabulary
 needed by policy management independent of the form and content of the
 policy, (ii) a more specific model that refines the generic model to
 specify how to build policy rules of the event-condition-action paradigm,
 and (iii) the working group will investigate the practically of building
 policy rules that declaratively specify what goals to achieve (this is
 often called "intent-based" policy) but not how to achieve those goals and
 may create a model accordingly.

NEW:

 The SUPA working group will develop a model for expressing policy at
 different levels of abstraction. This model is not designed as an
 all-encompassing model. Specifically, three model fragments are
 envisioned:
 (i) a generic model that defines concepts and vocabulary needed by policy
 management independent of the form and content of the policy,
 (ii) a more specific model that refines the generic model to specify how
 to build policy rules of the event-condition-action paradigm, and
 (iii) the working group will investigate the practically of building
 policy rules that declaratively specify what goals to achieve (this is
 often called "intent-based" policy) but not how to achieve those goals and
 may create a model accordingly.


INTRODUCTION, paragraph 7:
OLD:

 Out of scope of this working group is:
 to be used with protocols such as NETCONF/RESTCONF.
 -   Design of protocol-specific policies and specific design for embedded
 policies in network elements (which are usually interpreted in isolation,
 and often at timescales that require optimization for specific purposes).
 -   Specific handling of policies (although the application document will
 provide some examples), and therefore the specification of a policy engine
 that maps a specific policy instance to actual configuration snippets.

NEW:

 Out of scope of this working group is:
 -   The specification of a new policy protocol.
 -   Design of protocol-specific policies and specific design for embedded
 policies in network elements (which are usually interpreted in isolation,
 and often at timescales that require optimization for specific purposes).
 -   Specific handling of policies (although the application document will
 provide some examples), and therefore the specification of a policy engine
 that maps a specific policy instance to actual configuration snippets.


INTRODUCTION, paragraph 10:
OLD:

 2) If the working group considers it necessary, an information model
 composed of policy concepts and vocabulary.

NEW:

 2) If the working group considers it necessary, a generic information
 model composed of policy concepts and vocabulary.


INTRODUCTION, paragraph 11:
OLD:

 3) A set of YANG data models consisting of a base policy model for
 representing policy management concepts independent of the type or
 structure of a policy, plus an extension for defining policy rules
 according to the event-condition-action paradigm. Another extension for
 defining policy rules according to a declarative, or intent-based,
 paradigm, may be produced. These models will be designed to be generic and
 extensible.

NEW:

 3) A set of YANG data models consisting of a base policy model for
 representing policy management concepts independent of the type or
 structure of a policy, plus an extension for defining policy rules
 according to the event-condition-action paradigm. Another extension for
 defining policy rules according to a declarative, or intent-based,
 paradigm, may be produced. These models will be designed to be generic
 and extensible, and may apply to one or to multiple management domains.


INTRODUCTION, paragraph 12:
OLD:

 4) An applicability document providing a few examples that demonstrate how
 the generic policy models can be used to express policies that are
 relevant for network operators. The examples may tie into configuration
 models or network service models developed by other working groups.

NEW:

 4) An applicability document providing a few examples that demonstrate how
 the YANG policy data models can be used to express policies that are
 relevant for network operators. The examples may tie into configuration
 models or network service models developed by other working groups.


INTRODUCTION, paragraph 15:
OLD:

 The working group will communicate with other SDOs (MEF, TMF, ETSI) that
 are working on related issues.

NEW:

 The working group will communicate with other SDOs (MEF, TMF, ETSI) that
 are working on related issues.
 
 Milestones:
 Date        Milestone
 Apr 2016    Submit to the IESG an Informational document specifying the
 scope of the policy-based management framework and how it relates to
 existing work of the IETF
 Apr 2016    Informational document defining the generic information model
 composed of policy concepts and vocabulary
 Jun 2016    Submit to the IESG a Standard Track document defining YANG
 data models consisting of a base policy model for representing policy
 management concepts,
 Jun 2016    Submit to the IESG a Standard Track document defining a YANG
 data model for defining policy rules according to the
 event-condition-action paradigm
 Aug 2016    Submit to the IESG an Informational document that describes
 SUPA applicability a few examples that demonstrate how the YANG policy
 data models can be used
 Aug 2016    Discuss with the IESG possible re-chartering, including a YANG
 data model for defining policy rules according to a declarative, or
 intent-based, paradigm

X-Generator: pyht 0.35