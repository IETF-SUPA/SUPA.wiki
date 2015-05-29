SUPA CHARTER PROPOSAL (2015-05-08)

Rapid growth in the amounts and types of traffic flowing over
increasingly complex network architectures makes it significantly more
challenging for operations and management applications to manage
networks and to deploy new services than in previous times. Two
complementary mechanisms for dealing with this growing complexity are
the use of software abstractions to simplify monitoring and control
operations and the increase in programmatic control over the
configuration and operation of such networks. The first mechanism
enables simplified views of the network to be constructed, which hides
complex configuration detail and provides a smaller number of standard
control points to configure common functions. The second mechanism
uses the abstractions and control points to more quickly define and
manage network services. Moreover, combining these two mechanisms
provides additional and significant benefits in design and deployment
agility.

SUPA (Simplified Use of Policy Abstractions) uses these two mechanisms
to define a generic policy information model (GPIM). This is an
information model fragment, which is designed to be used as part of a
larger model. The GPIM represents different types of policy rules for
monitoring and controlling managed entities throughout the service
development and deployment lifecycle.

Information models are independent of language, protocol, repository,
and the level of abstraction used; hence, they can be used to generate
data models for configuration data. Configuration data represents
detailed information; this can also be generalized into an information
model in order to make specific configuration concepts more abstract,
and hence applicable to other uses. For example, SUPA is NOT rewriting
a new BGP, ACL, routing, QoS, or other type of data model; rather, it
is reusing those existing data models and abstracting them, so that
they can be more generally applicable and/or interoperate with other
types of data models.

The focus of the SUPA working group is on the interface north of the
controller (or other similar management entity) and south of the
service manager. SUPA uses multiple levels of abstraction, as defined
in the SUPA information models, to enable different actors in the
service development and deployment lifecycle to use a form of policy
that is most appropriate to their needs. The GPIM can be used to
generate new data models as well as define common concepts that
enable existing data models to better interoperable. This facilitates using diverse components and technologies to implement a network
service.

The purpose of the SUPA working group is to develop an information
model fragment for defining standardized policy rules at different
levels of abstraction, and to show how to map this fragment into YANG
data models. Specifically, three information model fragments are
envisioned:

(a) a generic information model that defines concepts needed by policy
    management independent of the form and content of the policy

(b) a more specific information model that refines the generic
    information model to specify how to build policy rules of the
    event-condition-action (ECA) paradigm

(c) a more specific information model that refines the generic
    information model to specify how to build policy rules that
    declaratively specify what goals to achieve (but not how to
    achieve those goals); this is often called "intent-based" policy

The working group will focus in the first phase of its work on
completing the set of information model fragments required to construct
the GPIM, which enables ECA and/or declarative policies to be defined
to monitor and control managed entities. The GPIM will be mapped to a
set of concrete YANG data models that define how to manage and
communicate policies between systems.

The working group will use the distributed data center (DDC) use case,
which includes policy-driven monitoring and control of inter-datacenter
virtual private networks (VPNs) of various types. This is used to
validate that the GPIM is implementable and usable.

The working group will coordinate with the L3SM working group working
on layer 3 VPN service models, and the I2RS working group working on
generic network topology models.

Work items for this phase include:

1) A generic policy information model for representing policy
   management concepts independent of the type or structure of a
   policy

2) A more specific information model, based on the above generic
   policy information model, for defining policy rules according to
   the ECA paradigm.

3) A more specific information model, based on the above generic
   policy information model, for defining policy rules according to a
   declarative, or intent-based, paradigm.

4) A set of core YANG models that express the concepts defined in the
   three information models in a concrete data model. These models
   will be designed to be generic and extensible.

5) A document describing a collection of policies relevant in the DDC
   use case that can be used to validate the usability of the GPIM.
   
The working group will communicate with other SDOs (MEF, TMF, ETSI)
that are working on related issues.
