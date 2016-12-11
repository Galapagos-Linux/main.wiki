# NOTICE
This is a draft constitution, a living document, and not yet in effect. For now, consensus-based governance is the rule.

# Introduction
This document is a rough draft for a "constitution" for Galapagos. All operations in Galapagos shall be conducted in accordance with the contents of this document.

## Intent
This document intends to create a framework for the distribution with the following aims:

- Allow for smooth operation of the distribution
- Enable efficient and fair conflict resolution
- Explain the rights of users and developers in the process
- Avoid the need to make things up on the spot
- Avoid becoming a bloated document prone to rule lawyering (and discouraging [pettifogging](http://en.wiktionary.org/wiki/pettifoggery))
- Procedures for amending this document

## Goal
The distribution shall endeavour to uphold the following tenets:

- Quality packages that do not crash or misbehave
- Security issues are patched in a timely manner and are not swept under the rug
- Avoiding internal strife and drama, whilst respecting individual differences
- Respect for the opinion of users, with developers acting in the best interests of the distribution and the users
- Maintain a diverse and open distribution where anyone is welcome to assist

# Structure
The organisation shall consist of its developers. The developers shall work to the common goal of furthering the distribution's aims

## Developer tenets
All the developers shall uphold the following tenets:

- Be respectful and courteous to other developers and users
- Be tolerant of the diversity of other members and users
- Avoid actions which bring disgrace, shame, or disrepute to the distribution
- Uphold the goals of the distribution

## Council
The primary leadership shall consist of a council of no fewer than 3 members, elected by [single transferrable vote](http://en.wikipedia.org/wiki/Single_Transferrable_Vote) by all members of the distribution. Council elections are only considered valid if no fewer than ½ of developers in the distribution vote.

Council elections are compulsory and shall take place over a period of 4 weeks every year. Developers with no acceptable excuse for not voting (illness, vacation, etc.) for the vote shall be removed.

Members of council shall not serve more than two total terms, consecutive or non-consecutive.

Members of council, or the whole council, shall be subject to removal from the coucnil if ⅕ of developers successfully submit a signed petition. The member (or members) shall be removed with a ⅗ overall vote. The vacancy or vacancies shall be filled by the normal procedure for electing members of council.

## Arbitration
An arbitration committee shall be formed, consisting of no fewer than 3 members, none of which may be head of the distribution council. The arbitration committee handles disputes within the distribution between users. It shall have the power to suspend users and issue warnings, but a user may not be suspended for longer than 30 days. The arbitration committee shall also have the power to refer developers to council for expulsion.

Arbitration committee members shall be appointed by ⅗ vote of council, or elected by developers. Members may be removed by ⅘ vote of council or developers.

Users are entitled to arbitration against developers, and developers are entitled to arbitration against users. However, user to user disputes are outside the purview of the arbitration committee. Punishments against users shall be limited to explusion from distribution activities.

All meetings of the arbitration committee are to be conducted with a public audience (who may be muted). Both sides will have an opportunity to present their side of the dispute. Arbitration committee actions may only be overturned with a ⅗ vote of all members.

Members of the arbitration committee shall perform auxillary duty as community moderators, enforcing distribution and developer tenets, and moderating discussions.

The arbitration committee has the right to refuse to hear any case if they believe other forms of arbitration will work, or if arbitration is not required.

All decisions, regardless of disposition, or if the case was refused, may be appealed to council and overturned with a ⅗ vote.

## Creation and removal of developers
Developers may be added by a ⅗ majority vote of the existing developers, or by council. Developers may only be removed by council or developers with a ⅘ vote.

## Groups
Developers may form groups (or "projects") with specific goals. The following development groups shall exist:

- ebuild developers

By default, all users are members of the ebuild development group unless otherwise specified.

Subgroups may be created to serve specific aims, such as for Python ebuilds.

### Group elections
Groups shall elect a lead by simple majority annually, with elections taking place over a period of 4 weeks. Developer participation is required or they shall be removed from the group. Only members of the group may vote. Users may vote in the election, if special dispensation is granted by the project lead.

## Non-discrimination
No user or developer may be discriminated against for any grounds besides personal character. This includes (but is not limited to) race, religion, belief, creed, sex, gender identity, sexual orientation, disability, political affiliation, or sexual habits. Open bigotry shall not be tolerated.

Cases under said clause shall be handled by the arbitration committee.

# Main tree operations
* *(**NOTE**: this portion is provisional until a proper procedure a la GLEP's is created; this will then be located there)*

The main tree consists of all the ebuilds in the distribution. They may be edited by anyone in the ebuild developer group. Maintainers shall adopt packages and be responsible for all bugs in the package. Other developers may modify the package, but shall send courtesy notices to the developer in question.

Once daily, a pull shall be made from the gentoo main tree into our distribution's, with conflicting packages managed by their respective maintainers.

Groups may co-maintain packages, but there must be a responsible person for each package.

# Infrastructure
Infrastructure shall be managed by the infrastructure committee. All infrastructure operations are to be open to the public, except where sensitive information such as SSL keys are involved.

# Amendments
This document may be amended by ⅘ majority of council or developer approval. Amendments may be proposed at any time.

# Effect
This document shall not take effect until enough developers have assembled to approve it and bring the distribution organisation operational.

Interim governance will be provided by [consensus decision-making](https://en.wikipedia.org/wiki/Consensus_decision-making).

