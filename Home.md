# MakeIt Labs RATT - _RFID All The Things_

## Background

MakeIt Labs has experienced unprecedented growth in its 6 year history, hovering around 200 members as of early 2017.  This represents a ~100% growth in a span of about 15 months.  In the past, word-of-mouth and the honor system were barely sufficient to control access to much of the equipment and tools available at the Lab.  A few key pieces of equipment had RFID lockouts (e.g. laser cutter, 3D printer, wood shop door), but most did not.

As the membership has grown, the organization has adapted by instituting Resource Managers.  These individuals are responsible for managing areas or individual pieces of equipment.  Resource Managers are responsible for setting policies, training members, and maintaining the equipment for their area.  With the drastic increase in membership size, incidents of equipment misuse and unreported damage have increased as the equipment sees more overall usage.  Centrally managed, fine-grained electronic lockout/control of equipment has been a long-term desire that has finally risen to the top of the priority queue.

Coincident with the move to the new building in early 2016, legacy RFID control systems that controlled building access were phased out and replaced.  The old system had numerous problems not worth discussing here, but of note is that the new system was designed with the eventual goal of incorporating equipment/tool access.  The system is based around a database-driven backend (see [authbackend](https://github.com/makeitlabs/authbackend)) that resource access control nodes can poll to obtain Access Control Lists (ACL).  The first access control nodes developed were based on Raspberry Pi, and have been reliably controlling building access since early 2016 (see [doorbot](https://github.com/makeitlabs/doorbot)).



