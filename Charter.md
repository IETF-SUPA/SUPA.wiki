SUPA CHARTER PROPOSAL (2015-05-29)

Rapid growth in the amounts and types of traffic flowing over
increasingly complex network architectures makes it significantly more
challenging for operations and management applications to manage
networks and to deploy new services than in previous times. Two
complementary mechanisms for dealing with this growing complexity are
the use of software abstractions to simplify monitoring and control
operations and the increase in programmatic control over the
configuration and operation of such networks. 

SUPA (Simplified Use of Policy Abstractions) aims at defining a
generic policy information model (GPIM). The GPIM can represent
different types of policy rules for controlling managed entities
throughout the service development and deployment lifecycle. The GPIM
information model will be mapped into corresponding YANG data models
to support interoperable implementations that can exchange and modify
generic policies using protocols such as NETCONF/RESTCONF.

Policies embedded in the configuration of network elements are not the
scope of SUPA. Below are some examples of embedded policies that are
not in the scope of SUPA:

  - packet filtering policies
  - packet marking and scheduling policies
  - route imported and export policies
  - authorization policies (configured on network elements)

The focus of SUPA are generic policies that control the configuration
of network elements. Generic policies express how network elements
should be configured. The interpretation of generic policy can be done
outside of network elements and the interpretation typically results
in configuration changes of collections of network elements. Contrary
to this, embedded policies are usually interpreted on network elements
in isolation and often at timescales that require to optimize the
representation of embedded policies for the specific purpose.

SUPA will be designed to work together with network service models.
In particular, the creation of a network service instance should be
able to trigger the execution of SUPA policies and the same is true
for the deletion of network service instances or any other major state
changes during the network service development and deployment
lifecycle. SUPA will be loosely bound to network service models. In
particular, SUPA will also allow operators to express policies that
are not bound to specific network service instances.

The SUPA working group will develop an information model for
expressing policy at different levels of abstraction.  Specifically,
three information model fragments are envisioned: (i) a generic
information model that defines concepts needed by policy management
independent of the form and content of the policy, (ii) a more
specific information model that refines the generic information model
to specify how to build policy rules of the event-condition-action
paradigm, and (iii) a more specific information model that refines the
generic information model to specify how to build policy rules that
declaratively specify what goals to achieve (but not how to achieve
those goals); this is often called "intent-based" policy. The SUPA
working group will translate the generic policy information model into
concrete YANG data models that define how to manage and communicate
policies between systems.

List of work items:

1) A framework document that explains the scope of the generic policy
   framework and how it relates to existing work of the IETF.

2) A generic policy information model consisting of a base policy
   information model for representing policy management concepts
   independent of the type or structure of a policy, an extension of
   the base policy information model for defining policy rules
   according to the event-condition-action paradigm, and an extension
   of the base policy information model for defining policy rules
   according to a declarative, or intent-based, paradigm.

3) A set of YANG data models that express the concepts defined in the
   generic policy information model in concrete data models. These
   models will be designed to be generic and extensible.

4) A use cases document providing a number of examples that
   demonstrate how the generic policy models can be used to express
   policies that are relevant for network operators. The examples may
   tie into network service models developed by other working groups.

The working group will decide how the work items are best mapped into
deliverables.
   
The working group will coordinate with the L3SM working group working
on layer 3 VPN service models, and the I2RS working group working on
generic network topology models.

The working group will communicate with other SDOs (MEF, TMF, ETSI)
that are working on related issues.
